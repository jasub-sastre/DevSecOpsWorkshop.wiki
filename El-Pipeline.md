## Los mismos controles en local y en GitHub

El pipeline no contiene lógica propia escondida: los jobs llaman a los **mismos scripts** que se pueden ejecutar en cualquier máquina. Por eso, antes de subir el código a GitHub, ejecutamos cada control en local y comprobamos que pasa.

| Job del pipeline (check requerido) | Equivalente en local | Resultado local |
|---|---|---|
| `Build, pruebas, cobertura y arquitectura` | `mvn -B verify` y `mvn -B test -Dtest=ArquitecturaTest` | 60 + 4 pruebas, cobertura del dominio 100 %, 4 reglas de arquitectura |
| `SAST (CodeQL)` | Solo corre en GitHub | n/a |
| `SCA (dependencias con Trivy)` | `scripts/sca.sh` | 0 vulnerabilidades |
| `Secretos (Gitleaks)` | `scripts/secretos.sh` | 5 commits, 0 secretos |
| `Imagen Docker y escaneo (Trivy)` | `scripts/escaneo-imagen.sh reservas:local` | 0 vulnerabilidades |

Los **umbrales** (cobertura, SLO, severidades) están escritos en el repositorio (`pom.xml`, `perf/slo.js`, scripts), no en la configuración de GitHub. Así nadie puede relajarlos desde una pantalla sin dejar un cambio revisable en el historial.

> La descripción detallada de cada job, sus reportes y la ejecución en GitHub se documentan en la fase de integración continua.

## Primera ejecución del pipeline en GitHub

Con el repositorio público `jasub-sastre/DevSecOpsWorkshop` vacío, se publicó la rama `main` con `git push -u origin main`. Ese push dispara el workflow **CD** (`cd.yml`), que invoca primero al workflow **CI** (`ci.yml`) y, solo si este termina en verde, construye, escanea, publica y firma la imagen del servicio.

El resultado de la primera ejecución fue:

- Los **cinco trabajos de CI** terminaron en verde: build/pruebas/cobertura/arquitectura, SCA, SAST (CodeQL), secretos (Gitleaks) e imagen (Trivy).
- El trabajo **Publicar la imagen en GHCR** terminó en verde.
- Los trabajos de **despliegue y reversión** se omitieron, como se esperaba: el despliegue permanece desactivado hasta configurar el runner y la variable `DESPLIEGUE` (Fase 3).

<img width="1309" height="649" alt="E2-01" src="https://github.com/user-attachments/assets/f435781f-7ac7-4a7e-a665-2f9fbf34b103" />

La imagen quedó publicada en GitHub Container Registry con dos etiquetas: la versión del proyecto (`1.0.0`) y el identificador inmutable del commit (`sha-<commit>`), lo que permite trazar cada imagen hasta el código exacto que la produjo.

<img width="1073" height="631" alt="E2-02" src="https://github.com/user-attachments/assets/94ac471b-4fbd-4080-8771-3fed36b74d32" />


## Primer Pull Request y artefactos de CI

Para que los cinco checks existieran en GitHub (condición para exigirlos luego en el ruleset), se abrió el primer Pull Request desde la rama `docs/integrantes`, que agrega el archivo `integrantes.txt`. El workflow **CI** se ejecutó sobre la rama y sobre el Pull Request.

<img width="873" height="668" alt="E2-06-pr-checks" src="https://github.com/user-attachments/assets/9783fb39-944b-49a8-98da-4fb8969ef6d2" />

Cada ejecución de CI conserva como artefactos los reportes de los controles, que sirven de evidencia auditable:

| Artefacto | Control |
| --- | --- |
| `reportes-pruebas` | Pruebas, cobertura y arquitectura |
| `reporte-sast` | Análisis estático con CodeQL (SARIF) |
| `reporte-sca` | Dependencias con Trivy |
| `reporte-secretos` | Escaneo de secretos con Gitleaks |
| `reporte-imagen` | Escaneo de la imagen Docker con Trivy |

<img width="1316" height="647" alt="E2-07-artifacts" src="https://github.com/user-attachments/assets/07760415-e42b-47ae-a546-382ac510a367" />


## Integración a `main` con aprobación independiente

Con el ruleset activo, el Pull Request de `integrantes.txt` solo pudo integrarse cuando se cumplieron tres condiciones: los cinco checks de CI en verde, la aprobación de una persona distinta al autor y la resolución de las alertas de code scanning de severidad alta.

<img width="1270" height="663" alt="E2-09a" src="https://github.com/user-attachments/assets/918ba41a-943d-492c-bad4-2301ed8b3566" />

Al integrar el Pull Request, el workflow **CD** se ejecutó sobre `main`: CI, publicación de la imagen en GHCR y omisión de los trabajos de despliegue (la ejecución en el runner se habilita en la siguiente fase).

<img width="1160" height="517" alt="E2-09b" src="https://github.com/user-attachments/assets/cb4bd837-7157-4e07-8248-360e82e9f27a" />
