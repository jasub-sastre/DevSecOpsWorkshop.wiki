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
