## 1. Los mismos controles en local y en GitHub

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