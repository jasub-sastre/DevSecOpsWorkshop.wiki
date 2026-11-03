## 1. Ejecución local del sistema (Docker Compose)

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