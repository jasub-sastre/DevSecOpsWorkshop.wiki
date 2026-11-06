## 1. Pruebas y cobertura del dominio

Antes de revisar la arquitectura, el pipeline comprueba que el código compila y que las pruebas pasan. Lo ejecutamos en local con el mismo comando que usa el job `Build, pruebas, cobertura y arquitectura`:

```sh
mvn -B verify
```

Este comando hace tres cosas en orden:

1. **Pruebas unitarias (surefire):** 60 pruebas sobre el dominio, la aplicación y el controlador. Resultado: 60 ejecutadas, 0 fallos.
2. **Pruebas de integración (failsafe):** 4 pruebas contra un PostgreSQL real que Testcontainers levanta en Docker. Resultado: 4 ejecutadas, 0 fallos.
3. **Umbral de cobertura (JaCoCo):** el build falla si la cobertura de líneas del paquete `dominio` baja de **80 %**. El enunciado exige al menos 70 %; el repositorio usa 80 % porque el dominio es pequeño y concentra las reglas de negocio. El umbral vive en el `pom.xml` (`jacoco.cobertura.dominio`), no en la configuración de GitHub, así que el resultado es el mismo en nuestra máquina y en el pipeline.

**Resultado en nuestra máquina:** `BUILD SUCCESS`, `All coverage checks have been met` y una cobertura del paquete `dominio` del **100 %**.


<img width="567" height="221" alt="E1-02x" src="https://github.com/user-attachments/assets/ceb557df-896a-4969-ab6b-8651360b6469" />

<img width="565" height="135" alt="E1-02a" src="https://github.com/user-attachments/assets/6702c797-521c-4a6b-aee2-fd155122b94e" />

.
<img width="563" height="365" alt="E1-02b" src="https://github.com/user-attachments/assets/0921d659-a8e5-4442-af6b-875140178701" />


<img width="1143" height="216" alt="E1-03-Jacoco-dominio" src="https://github.com/user-attachments/assets/7906865b-ae99-45fc-9358-0bcb0f8bad4e" />

**Por qué importa:** el umbral de cobertura es un *quality gate*: una condición que un cambio debe cumplir para seguir avanzando. Si alguien borra pruebas o agrega reglas de negocio sin probarlas, la cobertura baja y el pipeline se detiene antes de llegar a `main`.

## 2. Reglas de arquitectura con ArchUnit

El servicio sigue la **arquitectura hexagonal** (ADR-001): el dominio está en el centro y todo lo demás depende de él, nunca al revés. Para que esa decisión no se pierda con el tiempo, la convertimos en pruebas automáticas llamadas **funciones de aptitud** (*fitness functions*): pruebas que no verifican la lógica de negocio sino una propiedad de la arquitectura.

`ArquitecturaTest.java` contiene cuatro reglas:

| Regla | Qué verifica |
|---|---|
| `dominioNoDependeDeCapasExternas` | Ninguna clase de `dominio` usa `aplicacion`, `adaptadores` ni `configuracion`. |
| `dominioNoDependeDeFrameworks` | El dominio no usa Spring, JPA, Hibernate, Bean Validation ni Jackson. |
| `aplicacionSoloDependeDelDominioYDeSusPuertos` | La aplicación solo usa el dominio, sus puertos y `java.*`. |
| `adaptadoresAisladosEntreSi` | Los adaptadores dependen hacia adentro y no se conocen entre sí. |

Las ejecutamos solas con el mismo comando que usa el pipeline en su paso *Reglas de arquitectura*:

```sh
mvn -B test -Dtest=ArquitecturaTest -Dsurefire.failIfNoSpecifiedTests=false
```

**Resultado:** 4 pruebas ejecutadas, 0 fallos, `BUILD SUCCESS`.

<img width="569" height="132" alt="E1-04-archunitx" src="https://github.com/user-attachments/assets/90db19c6-7145-4ca1-8caa-84113ecb9f11" />

<img width="560" height="269" alt="E1-04-archunit" src="https://github.com/user-attachments/assets/de4aa48d-daef-4934-9e11-d4039d1ed7af" />

**Por qué importa:** una violación del diseño puede compilar y pasar todas las pruebas de negocio y aun así romper la arquitectura (por ejemplo, usar una utilidad de Spring dentro de `Reserva`). Estas reglas hacen que ese cambio detenga el pipeline. La ejecución en rojo y su corrección se documentan en la sección siguiente (Ejercicio 3).

## 3. Objetivo de nivel de servicio (SLO) con k6

Un **SLO** es una promesa de calidad escrita como número. El de este sistema está en `perf/slo.js` como umbrales que k6 evalúa:

| Umbral | Significado |
|---|---|
| `http_req_duration: p(95)<500` | El 95 % de las peticiones responde en menos de 500 ms. |
| `http_req_failed: rate<0.01` | Menos del 1 % de las peticiones falla. |
| `checks: rate>0.99` | Más del 99 % de las verificaciones funcionales pasa. |

La prueba genera 20 iteraciones por segundo durante 30 segundos: 4 de cada 5 consultan reservas y 1 de cada 5 crea y cancela una. Se ejecuta con:

```sh
scripts/slo.sh
```

k6 corre como un servicio de Compose (perfil `pruebas`) en la misma red que la aplicación y guarda el resumen en `reportes/slo.txt`. Si un umbral no se cumple, k6 termina con código 99 y el script falla. **Es el mismo script que ejecuta el pipeline contra el sistema desplegado**, y de su resultado depende la reversión automática.

**Resultado en nuestra máquina:**

| Medida | Valor |
|---|---|
| p(95) de la duración de las peticiones | 61,3 ms (umbral: 500 ms) |
| Peticiones fallidas | 0,00 % (umbral: menos del 1 %) |
| Verificaciones exitosas | 100 % (826 de 826) |
| Iteraciones | 600 a unas 20 por segundo |

<img width="559" height="584" alt="E1-08" src="https://github.com/user-attachments/assets/4f09f234-aea6-46fc-920d-b0b02eb725fd" />

### Hallazgo H-02: el costo de BCrypt y el SLO

Con HTTP Basic, el servidor verifica la clave **en cada petición**. Con el costo por defecto de BCrypt (10), cada verificación tarda decenas de milisegundos y, bajo carga, el p95 de esta misma prueba subió a varios segundos (8,3 s según el enunciado), incumpliendo el SLO. Con costo 4 el p95 baja a decenas de milisegundos, como en nuestra medición.

Decidimos **aceptar el riesgo** (hallazgo H-02 en `docs/seguridad.md`) usando costo 4 (`SeguridadConfig.COSTO_BCRYPT`), por esta razón: los hashes solo existen en memoria, porque las claves llegan por variables de entorno y nunca se guardan en disco ni en la base de datos. Un costo alto protege contra el robo de una base de hashes, y aquí no hay ninguna base de hashes que robar.

Si las claves estuvieran almacenadas en la base de datos, la decisión cambiaría: ahí sí un costo bajo facilitaría descifrar los hashes robados, y habría que subir el costo y evitar verificarlos en cada petición, por ejemplo con tokens que se validan sin recalcular un hash. Esa es la corrección propuesta en el registro.

**Por qué importa:** muestra que un control de seguridad (BCrypt) y un objetivo de desempeño (SLO) pueden entrar en conflicto, y que la decisión debe quedar justificada y registrada, no simplemente tomada.


## Ejercicio 3: el dominio depende de Spring (violación y recuperación)

**Cambio introducido.** En la rama `ejercicio/arquitectura-rota` se reemplazó, en la clase de dominio `Reserva`, la validación de Java puro `registradaPor == null || registradaPor.isBlank()` por `StringUtils.hasText(...)` de Spring, lo que obliga a importar `org.springframework.util.StringUtils` dentro de la capa de dominio.

**Resultado (rojo).** El código compila y las pruebas de negocio pasan, pero las pruebas de arquitectura (ArchUnit) fallan con `Architecture Violation`: la regla de la arquitectura hexagonal prohíbe que el dominio dependa de frameworks. El check `Build, pruebas, cobertura y arquitectura` queda en rojo y el check de imagen no se ejecuta, porque depende de este.

<img width="1314" height="648" alt="E2-16" src="https://github.com/user-attachments/assets/65cceb06-d9df-4a22-b7cc-cfb3fd065487" />

**Recuperación (verde).** Se revirtió el cambio con `git revert`, lo que añade un nuevo commit que deshace el anterior y conserva a la vista la historia de fallo y corrección. El mismo check pasó a verde.

<img width="694" height="647" alt="E2-17" src="https://github.com/user-attachments/assets/0a798b0a-9cc1-4bc4-966d-fdc83e2041f1" />

El Pull Request se cerró sin integrar y la rama se eliminó.

<img width="939" height="563" alt="E2-18" src="https://github.com/user-attachments/assets/34ac4f0a-c9b0-4197-80b5-838f33cf2a31" />


## SLO verificado sobre el sistema desplegado
El SLO (p95 < 500 ms y errores < 1 %, definido en `perf/slo.js`) no se mide solo en local: el job `Desplegar y verificar` ejecuta `scripts/slo.sh` con k6 contra el sistema ya desplegado en el runner y publica el reporte como artefacto `reporte-slo`. En el Ejercicio 5 este control detectó una versión lenta (p95 = 768.68 ms) que las pruebas del Pull Request no podían ver, y desencadenó la reversión automática.

<img width="1287" height="675" alt="E3-06aa" src="https://github.com/user-attachments/assets/767aff8f-9b31-486c-8c39-d7ea29f6452b" />

<img width="1297" height="667" alt="E3-06a" src="https://github.com/user-attachments/assets/2aef350c-4df6-4053-a968-081031e6818c" />

<img width="1292" height="618" alt="E3-07" src="https://github.com/user-attachments/assets/a135cf92-d480-473e-acfd-7e7f32dd1b1f" />

<img width="1309" height="579" alt="E3-16" src="https://github.com/user-attachments/assets/d2f7e55d-19ad-43bb-a3b8-1b9481197321" />
