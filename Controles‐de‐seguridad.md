## Los cuatro controles de seguridad (ejecución local)

El pipeline ejecuta cuatro controles de seguridad como *quality gates*: condiciones que un cambio debe cumplir para seguir avanzando. Los umbrales viven **en el repositorio** (scripts y `pom.xml`), no en la configuración de GitHub, así que se pueden reproducir en la máquina del desarrollador con los mismos scripts que usa el pipeline.

| Control | Qué analiza | Umbral que falla | Script |
|---|---|---|---|
| **SCA** (análisis de dependencias) | Las librerías de terceros de `pom.xml` | HIGH o CRITICAL con corrección disponible | `scripts/sca.sh` |
| **Imagen Docker** | Paquetes del sistema operativo y `app.jar` dentro de la imagen | CRITICAL con corrección disponible | `scripts/escaneo-imagen.sh` |
| **Secretos** | Código y **todo el historial de git** | Cualquier secreto detectado | `scripts/secretos.sh` |
| **SAST** (análisis estático) | Nuestro propio código | Severidad >= 7.0 sin tratar | `scripts/umbral-sast.sh` |

Una vulnerabilidad se considera *con corrección* cuando ya existe una versión del componente que la resuelve. Si no hay corrección, el control no puede exigir que se aplique, y el hallazgo se registra como riesgo aceptado.

### SCA (dependencias)

```sh
scripts/sca.sh
```

Trivy analiza `pom.xml` usando la caché de Maven. **Resultado: 0 vulnerabilidades.** Esto es posible porque el `pom.xml` fija `tomcat.version` y `jackson-bom.version`. Con las versiones que trae Spring Boot 4.1.1, este control fallaría: Tomcat 11.0.24 tiene tres vulnerabilidades CRITICAL y Jackson 3.1.5 cinco HIGH, todas con corrección (hallazgos H-03 y H-04 en `docs/seguridad.md`).

<img width="568" height="243" alt="E1-09" src="https://github.com/user-attachments/assets/07b1b1d6-ad5a-4d28-bf2e-6dd7caa9567a" />

### Imagen Docker

```sh
scripts/escaneo-imagen.sh reservas:local
```

Una librería puede estar bien en `pom.xml` y llegar vulnerable a la imagen por otro camino (por ejemplo, un paquete de Ubuntu de la imagen base). **Resultado: 0 vulnerabilidades** en `reservas:local (ubuntu 24.04)` (136 paquetes) y en `app/app.jar`. Los hallazgos MEDIUM y LOW sin corrección publicada del sistema operativo base se aceptan y están registrados como H-05.

<img width="564" height="348" alt="E1-10" src="https://github.com/user-attachments/assets/a0d5d3fc-d60b-42c7-9d9d-cd9edd3af502" />

### Secretos

```sh
scripts/secretos.sh
```

Gitleaks revisa **todos los commits**, no solo los archivos actuales, porque una clave que se subió una vez y se borró después sigue visible en el historial. **Resultado: 5 commits analizados, ningún secreto encontrado.** Las claves del sistema viven en `.env`, que está en `.gitignore`, y en el pipeline salen de GitHub Secrets.

<img width="567" height="318" alt="E1-11" src="https://github.com/user-attachments/assets/925a2316-7000-48eb-8e58-fc70e5a5e619" />

### SAST (solo en GitHub)

CodeQL necesita su motor y la pestaña de seguridad de GitHub, por lo que corre únicamente en el job `SAST (CodeQL)` del pipeline. El script `scripts/umbral-sast.sh` lee el reporte SARIF de CodeQL y aplica el umbral de 7.0. El repositorio tiene un hallazgo conocido, `java/spring-disabled-csrf-protection` (8.8), tratado como **riesgo aceptado** (H-01): la API no usa sesiones ni cookies y solo acepta JSON. Está registrado en `.github/codeql/excepciones-sast.txt`; un hallazgo que no esté registrado allí hace fallar el control. Su ejecución se documenta en la sección del pipeline.

### SBOM (inventario de la imagen)

```sh
scripts/sbom.sh reservas:local
```

El SBOM no es un *quality gate* (no puede fallar el build): es el inventario de todo lo que contiene la imagen, en formato CycloneDX. **Resultado: 223 componentes (85 librerías Java y 136 paquetes del sistema operativo).** Sirve para trazabilidad: cuando se anuncia una vulnerabilidad nueva se consulta el inventario en vez de adivinar. Por ejemplo, el SBOM confirma que dentro de la imagen quedó `tomcat-embed-core` **11.0.26**, la versión corregida que fijó el `pom.xml`.

<img width="566" height="137" alt="E1-12" src="https://github.com/user-attachments/assets/7318b34b-8a67-453e-9090-9f3eb0490834" />

**Por qué importa:** cada control cubre un riesgo distinto (código propio, dependencias, imagen, secretos). Que ninguno falle hoy no es el objetivo: el objetivo es que **mañana** un cambio que introduzca un problema sea detenido antes de llegar a `main`. Eso se demuestra en la sección de pruebas del pipeline.

## Dependabot y configuración de CodeQL

Se activaron en el repositorio los controles de seguridad nativos de GitHub para la cadena de dependencias:

- **Dependabot alerts:** GitHub compara las dependencias del `pom.xml` con su base de avisos de seguridad y alerta cuando aparece una vulnerabilidad publicada después del último escaneo del pipeline.
- **Dependabot security updates:** ante una alerta, GitHub abre automáticamente un Pull Request con la versión corregida.
- **Dependabot version updates:** configurado en `.github/dependabot.yml`, abre semanalmente Pull Requests de actualización de dependencias y de acciones de GitHub.

<img width="1101" height="636" alt="E2-03" src="https://github.com/user-attachments/assets/b5851cf3-511f-4843-b99b-4d6698731c18" />

**CodeQL en modo avanzado.** El análisis estático (SAST) se ejecuta desde nuestro propio workflow (`ci.yml`), lo que nos permite aplicar el umbral de severidad 7.0 y el registro de excepciones. Por eso la *configuración predeterminada* (default setup) de CodeQL se mantiene **desactivada**: tener ambas a la vez provoca un conflicto al subir los resultados SARIF.

<img width="835" height="344" alt="E2-04" src="https://github.com/user-attachments/assets/d06155c3-f429-45b1-83a4-b93a6fb1f6cd" />


## Protección de la rama `main` (ruleset `proteger-main`)

Ningún cambio llega a `main` sin pasar por el pipeline y por una revisión humana. Se creó el ruleset `proteger-main`, en estado **Active** y aplicado a la rama predeterminada, con estas reglas:

- **Pull Request obligatorio** con **1 aprobación** requerida: nadie, ni el dueño del repositorio, puede subir cambios directamente a `main`.
- **Cinco checks de estado obligatorios**: `Build, pruebas, cobertura y arquitectura`, `SAST (CodeQL)`, `SCA (dependencias con Trivy)`, `Secretos (Gitleaks)` e `Imagen Docker y escaneo (Trivy)`.
- **Bloqueo de force push**, que impide reescribir el historial.
- **Resultados de code scanning**: CodeQL con alertas de severidad *High* o superior bloquean la integración.


<img width="1147" height="328" alt="E2-08-a" src="https://github.com/user-attachments/assets/318070c8-4559-4174-89cd-71c342aa7324" />

<img width="850" height="175" alt="E2-08-b" src="https://github.com/user-attachments/assets/18917d48-b046-4fee-af8c-d7fa36909583" />

<img width="791" height="149" alt="E2-08-c" src="https://github.com/user-attachments/assets/becb28e0-ea6e-4612-8375-f9f72e7d5d13" />

<img width="722" height="552" alt="E2-08-d" src="https://github.com/user-attachments/assets/6a9a810d-2a88-44e4-a1d2-8a95bc45e734" />

**Aclaración sobre el equipo.** El proyecto lo desarrolla una sola persona; para cumplir la regla de aprobación independiente, una segunda cuenta de GitHub (colaboradora externa con permiso de escritura) revisa y aprueba cada Pull Request.

**Hallazgo H-01 y la regla de code scanning.** La regla de code scanning lee las alertas de la pestaña *Security*, no el archivo de excepciones del pipeline. La alerta de CSRF (H-01, riesgo aceptado y documentado en `docs/seguridad.md`) se descartó allí como *Won't fix* con la misma justificación, para que ambos controles sean coherentes.


## Ejercicio 1: dependencia con vulnerabilidad crítica

**Cambio introducido.** En la rama `ejercicio/dependencia-vulnerable` se agregó al `pom.xml` la dependencia `org.apache.commons:commons-text:1.9`, afectada por **CVE-2022-42889** (conocida como *Text4Shell*, severidad crítica, con corrección disponible).

**Resultado.** El código compila y las pruebas de negocio pasan, pero el pipeline bloquea el cambio en dos controles independientes: **SCA** (árbol de dependencias) e **Imagen Docker y escaneo** (el mismo jar dentro de la imagen). Build, SAST y Secretos permanecen en verde, lo que demuestra que cada control detecta una clase distinta de riesgo.

<img width="605" height="647" alt="E2-10" src="https://github.com/user-attachments/assets/b3de9405-14a6-4c4b-8ea2-3fc7175a85f2" />

El log del trabajo fallido muestra la vulnerabilidad detectada:

<img width="1323" height="615" alt="E2-11a" src="https://github.com/user-attachments/assets/5a9102be-4f63-4dae-99cd-bc9d1848bb2d" />

<img width="1307" height="604" alt="E2-11b" src="https://github.com/user-attachments/assets/81c45fcd-2346-4a61-9a62-9a33deaef2d2" />

**Desenlace.** El ruleset impidió la integración. El Pull Request se cerró **sin integrar** y la rama se eliminó, de modo que la dependencia vulnerable nunca llegó a `main`.

<img width="824" height="632" alt="E2-12" src="https://github.com/user-attachments/assets/d7f0831e-995c-4211-af70-060384b8c894" />



## Ejercicio 2: llave expuesta en un archivo de configuración

**Cambio introducido.** En la rama `ejercicio/secreto-expuesto` se agregó al final de `application.properties` una línea `notificaciones.api-key=...` con un valor aleatorio inventado (generado localmente, nunca un secreto real).

**Resultado.** El control **Secretos (Gitleaks)** falló, detectando la regla `generic-api-key` en `application.properties` (`leaks found: 1`), con el valor ofuscado como `REDACTED`.

<img width="1301" height="674" alt="E2-13" src="https://github.com/user-attachments/assets/bf39d1ae-cd35-4ee3-9a7d-48a7765deebb" />

**Borrar la línea no basta.** Se hizo un segundo commit que elimina la llave del archivo, pero el control **siguió en rojo**: Gitleaks revisa todo el historial de commits, y el secreto permanece en el primer commit de la rama.

<img width="1247" height="667" alt="E2-14" src="https://github.com/user-attachments/assets/1785fd3e-fe87-4bee-8b26-4bbdb620c672" />

**Lección.** Ante un secreto real, eliminarlo del código es insuficiente: hay que **rotarlo** (invalidarlo y generar uno nuevo) y, si es necesario, reescribir el historial. El Pull Request se cerró sin integrar y la rama se eliminó.

<img width="822" height="672" alt="E2-15" src="https://github.com/user-attachments/assets/99fb4a33-4282-4f35-829b-c76c20b2b7d3" />


## Ejercicio 4: hallazgo de SAST sin tratar

**Cambio introducido.** En la rama `ejercicio/sast-sin-tratar` se eliminó del archivo `.github/codeql/excepciones-sast.txt` la línea del hallazgo **H-01** (CSRF deshabilitado, severidad 8.8), que está registrado como riesgo aceptado en `docs/seguridad.md`.

**Resultado.** CodeQL sigue reportando el hallazgo, pero ahora el quality gate de SAST lo cuenta como **sin tratar** y el check `SAST (CodeQL)` falla (`[PENDIENTE] 8.8 java/spring-disabled-csrf-protection`, `1 sin tratar`). Los demás checks permanecen en verde.

<img width="1299" height="632" alt="E2-19" src="https://github.com/user-attachments/assets/ba69f47f-1b3c-4d13-acba-b0c3c7972fe5" />

**Lección.** Una excepción es una decisión de riesgo documentada, no un modo de silenciar al escáner: el hallazgo solo se tolera si existe su registro con justificación, y quitar ese registro sin corregir el código deja el pipeline en rojo. El Pull Request se cerró sin integrar y la rama se eliminó.

<img width="909" height="622" alt="E2-20" src="https://github.com/user-attachments/assets/2046eca2-8dfa-4bc9-b11a-469b41c4698b" />
