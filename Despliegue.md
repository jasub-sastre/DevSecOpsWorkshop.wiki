## 1. Ejecución local del sistema (Docker Compose)

### Entorno de trabajo

El sistema se ejecutó en Windows 11 con Git Bash. Las herramientas necesarias y sus versiones son: Java 21 (Temurin), Maven 3.9, Docker y Docker Compose, y Git.

<img width="571" height="305" alt="E1-01" src="https://github.com/user-attachments/assets/fa9868da-3789-4e26-9c69-9a3a2fc6e6fb" />

Antes de automatizar el despliegue en GitHub, levantamos el sistema completo en nuestra máquina para entender qué se va a desplegar. El sistema son dos contenedores: la API (`app`) y PostgreSQL (`postgres`).

```sh
cp .env.example .env          # variables locales; .env está en .gitignore y nunca se sube
docker compose up -d --build  # construye la imagen y levanta ambos servicios
docker compose ps
```

La aplicación espera a que PostgreSQL esté sano (`depends_on` con `condition: service_healthy`) y su propio estado sale del `HEALTHCHECK` del `Dockerfile`. PostgreSQL solo es accesible desde la propia máquina (`127.0.0.1:5433`).

**Resultado:** ambos servicios en estado `(healthy)`.

<img width="566" height="232" alt="E1-05" src="https://github.com/user-attachments/assets/ba0c5067-d79a-49c4-8aeb-edf5ad1b8141" />

### Contenedor sin privilegios de administrador

```sh
docker compose exec app id
```

El proceso corre como `uid=10001(reservas)`, **no** como root. Si alguien lograra ejecutar código dentro del contenedor, no tendría privilegios de administrador.

<img width="563" height="76" alt="image" src="https://github.com/user-attachments/assets/c807ddd9-4af8-483d-8b07-9f822391981b" />

### Prueba manual de la API

Las claves se cargan desde `.env` para no escribirlas en los comandos:

| Petición | Resultado | Significado |
|---|---|---|
| Consultar reservas sin credenciales | `401` | La API exige autenticación. |
| Crear la reserva de la sala B-201 como gestor | `201` | Reserva creada. |
| Repetir la misma reserva | `409` | La sala ya está ocupada en ese horario. |


<img width="570" height="393" alt="E1-06b" src="https://github.com/user-attachments/assets/a7c8ca92-ca85-423d-97a7-29ac24d384a5" />

### Prueba de humo

```sh
scripts/smoke-test.sh local
```

La prueba de humo comprueba lo esencial: salud `UP`, versión desplegada, rechazo sin credenciales (`401`), y el ciclo crear, consultar y cancelar una reserva. Es **la misma** que ejecuta el pipeline después de cada despliegue; solo cambia la URL.

**Resultado:** `Prueba de humo superada`.

<img width="570" height="161" alt="E1-07" src="https://github.com/user-attachments/assets/c9e4cdf9-6f53-4f31-bce7-fb22ce4d6fc1" />

> **Incidencia de entorno (no afecta al sistema):** durante esta prueba un programa de terceros (`WsToastNotification.exe`) ocupaba el puerto 8090 y respondía en lugar de la API (código `501`). Lo identificamos con `netstat` y `tasklist`, lo desinstalamos y confirmamos que el puerto quedó solo para Docker. Moraleja: antes de interpretar una prueba local, verificar qué proceso está escuchando.

## 2. Mecanismo de despliegue (local)

El despliegue lo hace `scripts/deploy.sh <imagen:tag>`, el **mismo script** que usará el pipeline en el runner. Hace cuatro cosas:

1. Si la imagen viene de un registro (contiene `/`), la descarga; una imagen local se usa tal cual.
2. Guarda en `~/.reservas-despliegue/` qué imagen estaba desplegada (`actual`) y cuál estaba antes (`anterior`).
3. Ejecuta `docker compose up -d --no-build --wait`, que cambia **solo la imagen de la aplicación**.
4. Espera a que los contenedores estén `healthy`; si no lo logran en 180 segundos, el script falla.

Para practicarlo construimos dos versiones de la misma aplicación:

```sh
docker build --build-arg VERSION=1.0.0-v1 -t reservas:v1 .
docker build --build-arg VERSION=1.0.0-v2 -t reservas:v2 .
scripts/deploy.sh reservas:v1 && scripts/smoke-test.sh 1.0.0-v1
scripts/deploy.sh reservas:v2 && scripts/smoke-test.sh 1.0.0-v2
cat ~/.reservas-despliegue/actual ~/.reservas-despliegue/anterior
```

Después de desplegar la v2, el archivo `actual` contiene `reservas:v2` y `anterior` contiene `reservas:v1`. Cada despliegue se verifica con la prueba de humo indicando la versión esperada: si la aplicación responde otra versión, la prueba falla.


<img width="566" height="388" alt="E1-13" src="https://github.com/user-attachments/assets/7bae7824-35e8-4bc1-8f68-990f28858feb" />

## 3. Despliegue continuo desde GitHub

### 3.1 Runner autohospedado
El despliegue se ejecuta en un runner autohospedado instalado en esta máquina (Windows 11 con WSL2 Ubuntu 24.04, Docker Engine y systemd). Se registró con las etiquetas `self-hosted`, `linux` y `dyas` y se instaló como servicio (`svc.sh install/start`) para que siga activo al cerrar la terminal. Para que el sistema sea alcanzable desde otros equipos se usó la red *mirrored* de WSL2 y una regla de entrada del firewall para el puerto 8090.

**Riesgo y mitigación:** un runner autohospedado ejecuta en la máquina lo que diga el workflow. Por eso el repositorio exige aprobación para PR de colaboradores externos y los workflows solo usan el runner en `main`, en tags `v*` y en la reversión manual, nunca en Pull Requests (amenaza A7 de `docs/seguridad.md`).

[CAPTURA E3-01: Settings > Actions > Runners con el runner Idle y las etiquetas self-hosted, linux, dyas]
<img width="1185" height="411" alt="E3-01" src="https://github.com/user-attachments/assets/8f81b5e5-41c7-4fb4-8b6b-c697dc26f742" />

[CAPTURA E3-02: `sudo ./svc.sh status` con el servicio active (running)]
<img width="1102" height="411" alt="E3-02" src="https://github.com/user-attachments/assets/b00c9011-53e4-45df-91df-e14399186c7e" />

### 3.2 Environment `produccion`
Solo `main` y los tags `v*` pueden desplegar en este environment. Los secretos (`POSTGRES_PASSWORD`, `GESTOR_CLAVE`, `CONSULTA_CLAVE`) viven únicamente en GitHub, con valores generados con `openssl rand -base64 24`; las variables no sensibles (`POSTGRES_DB`, `POSTGRES_USER`, `GESTOR_USUARIO`, `CONSULTA_USUARIO`, `APP_URL`) son visibles. No se configuraron *Required reviewers*: es **despliegue continuo**, cada cambio aprobado y verificado llega a producción sin una aprobación manual adicional. Los jobs de despliegue se habilitan con la variable del repositorio `DESPLIEGUE = activo`.

<img width="1176" height="608" alt="E3-03a" src="https://github.com/user-attachments/assets/64b76b85-5bd6-486c-bd5b-093878e841d1" />

<img width="933" height="292" alt="E3-03b" src="https://github.com/user-attachments/assets/ccf18e0d-5455-409d-918d-ad95193ae970" />

<img width="929" height="383" alt="E3-03c" src="https://github.com/user-attachments/assets/f3c0ddd2-5bd2-44b5-880d-95006501c4f1" />

<img width="1257" height="576" alt="E3-04" src="https://github.com/user-attachments/assets/5fc22eec-58f5-4235-a997-68c95a6250ab" />

### 3.3 Primer despliegue
Al fusionar el PR del README (con aprobación de otro miembro), `cd.yml` ejecutó: los cinco jobs de CI, `Publicar la imagen en GHCR` (construye, escanea, genera el SBOM, publica y firma) y `Desplegar y verificar` en el runner `dyas`. Este último verifica la firma, despliega **por digest** (`@sha256:...`), ejecuta la prueba de humo y la prueba de carga del SLO y publica el artefacto `reporte-slo`.

[CAPTURA E3-05: ejecución del CD con todos los jobs en verde]
<img width="1262" height="623" alt="E3-05" src="https://github.com/user-attachments/assets/20ce382b-9c24-4b3e-b248-b325e9396e18" />

<img width="1287" height="675" alt="E3-06aa" src="https://github.com/user-attachments/assets/1ae2db3a-1bf0-4c6c-9850-9f6512c2a811" />

<img width="1297" height="667" alt="E3-06a" src="https://github.com/user-attachments/assets/af2e0ae7-d923-4f83-82e8-dbadad2f5832" />

<img width="1292" height="618" alt="E3-07" src="https://github.com/user-attachments/assets/8c4dfaa7-9068-43c7-980b-0f40d45f6e5b" />

Verificación desde otro dispositivo de la misma red:

<img width="1065" height="489" alt="E3-08" src="https://github.com/user-attachments/assets/6e3bd566-b767-46cb-bbc9-773d1b569df1" />

<img width="1197" height="654" alt="E3-09" src="https://github.com/user-attachments/assets/86cec715-1f97-48f4-8bd9-5e9ed29c2b14" />


### 3.4 Publicación de la versión v1.1.0
Una versión se publica con un tag `vX.Y.Z`. Primero se actualizó `<version>` en el `pom.xml` a `1.1.0` y se creó `CHANGELOG.md` mediante un Pull Request aprobado por otro miembro; después se creó y subió el tag:

```sh
git tag v1.1.0
git push origin v1.1.0
```

El tag lanzó el workflow CD, que publicó la imagen con las etiquetas `1.1.0` y `sha-<commit>`, la firmó y la desplegó en el runner. Se creó además el Release `v1.1.0` en GitHub con el registro de cambios. El sistema desplegado informa la versión en `/actuator/info`.

<img width="1040" height="572" alt="E3-10" src="https://github.com/user-attachments/assets/512ff091-64fd-473b-b0fb-ee55546733fe" />

<img width="1202" height="325" alt="E3-11" src="https://github.com/user-attachments/assets/92b5d2d4-e34f-4591-ae81-a9967dafe819" />

<img width="1242" height="548" alt="E3-12" src="https://github.com/user-attachments/assets/f020c5ee-8728-4369-8b14-8970accf61e7" />

> **Nota:** la etiqueta `1.0.0` se publicó dos veces (primer push y fusión del README), por lo que apunta a la imagen más reciente. Por eso las reversiones usan la etiqueta inmutable `sha-<commit>`, que nunca cambia.