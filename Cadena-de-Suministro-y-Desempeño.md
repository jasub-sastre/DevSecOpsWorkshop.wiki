# Cadena de suministro y desempeño

> Sección opcional del taller (no suma en la rúbrica): sirve como evidencia para el Proyecto 3.

## 1. Verificación manual de la firma y del SBOM

**Qué se quiere comprobar.** El escaneo de Trivy responde "¿esta imagen tiene vulnerabilidades conocidas?", pero no responde "¿quién la construyó?". La firma responde lo segundo: el workflow `cd.yml` firma cada imagen publicada **sin llaves** (Sigstore): GitHub le entrega al job un certificado de corta duración que dice "esta firma la hizo el workflow `cd.yml` de `jasub-sastre/DevSecOpsWorkshop`", y la firma queda anotada en Rekor, el registro público de Sigstore.

**Cómo se verificó.** Desde mi máquina (Windows 11, Git Bash, cosign ejecutado como contenedor) con `scripts/verificar-firma.sh`, el mismo script que usa el pipeline antes de desplegar. Imagen revisada: `ghcr.io/jasub-sastre/devsecopsworkshop:sha-d387c3b` (el commit de fusión del PR #13).

### 1.1 Firma válida

```sh
export GITHUB_REPOSITORY=jasub-sastre/DevSecOpsWorkshop
scripts/verificar-firma.sh ghcr.io/jasub-sastre/devsecopsworkshop:sha-d387c3b
```

El script descarga la imagen, obtiene su digest (`sha256:...`, el identificador del contenido, que no cambia aunque alguien mueva la etiqueta), verifica la firma de ese digest y termina con `==> Firma válida` y la referencia `...:sha-d387c3b@sha256:...`, que es la que se despliega.

[CAPTURA E4-01: terminal con `==> Firma válida` y la última línea con `@sha256:`]
<img width="561" height="605" alt="E4-01" src="https://github.com/user-attachments/assets/223e7ab4-596e-455b-a1a3-7af049309034" />

### 1.2 La misma verificación con otro repositorio falla

```sh
GITHUB_REPOSITORY=ScarlettSastre/DevSecOpsWorkshop scripts/verificar-firma.sh ghcr.io/jasub-sastre/devsecopsworkshop:sha-d387c3b; echo "exit=$?"
```

La imagen es la misma, pero la identidad esperada ahora es la de otro repositorio. El script termina con `FIRMA NO VÁLIDA` y código de salida 1. Esto demuestra que la verificación puede rechazar: una imagen no se acepta por su nombre, sino por quién la firmó.

<img width="563" height="483" alt="E4-02" src="https://github.com/user-attachments/assets/bde81ae0-78f8-4095-b345-c6a238acd73c" />

### 1.3 SBOM firmado (atestación)

Además de la firma, el pipeline adjunta a la imagen su SBOM en formato CycloneDX como **atestación** firmada. Se verifica con `cosign verify-attestation`:

```sh
MSYS_NO_PATHCONV=1 docker run --rm ghcr.io/sigstore/cosign/cosign:v3.1.3 verify-attestation --type cyclonedx \
  --certificate-identity-regexp "^https://github\.com/jasub-sastre/DevSecOpsWorkshop/" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/jasub-sastre/devsecopsworkshop:sha-d387c3b > /dev/null && echo "SBOM firmado por el pipeline"
```

<img width="566" height="223" alt="E4-03" src="https://github.com/user-attachments/assets/0b773fbe-d603-490f-b567-07707ec551db" />

### Problema encontrado: Git Bash cambió la expresión regular

La primera vez ejecuté el comando de 1.3 sin `MSYS_NO_PATHCONV=1`. Git Bash trató el argumento como una ruta de Windows y convirtió `github\.com` en `github/.com`; cosign respondió `no matching attestations ... expected SAN value to match regex "^https://github/.com/..."`. El error mostraba además el certificado real (`https://github.com/jasub-sastre/DevSecOpsWorkshop/.github/workflows/cd.yml@refs/heads/main`), así que la firma estaba bien y el fallo era solo del intérprete de comandos. Con `MSYS_NO_PATHCONV=1` (que `verificar-firma.sh` ya usa por dentro) funciona. Los scripts del repositorio lo evitan; el comando suelto del README no.


## 2. Ejercicio 6: una imagen que no construyó el pipeline

**Escenario.** Alguien con acceso al registro sube a mano una imagen propia con una etiqueta que parece legítima (`sha-manual`). La imagen es idéntica a una buena, así que el escaneo de Trivy la habría aprobado. La pregunta es si el pipeline la acepta como destino de una reversión.

**Preparación.** Con un token personal temporal (clásico, vencimiento de 1 día, solo permiso `write:packages`; no se usó `delete:packages` porque la versión se borra desde la web como dueño del paquete) inicié sesión en GHCR y subí la imagen:

```sh
docker login ghcr.io -u jasub-sastre
docker build --build-arg VERSION=9.9.9 -t ghcr.io/jasub-sastre/devsecopsworkshop:sha-manual .
docker push ghcr.io/jasub-sastre/devsecopsworkshop:sha-manual
```

[CAPTURA E4-04: página del paquete `devsecopsworkshop` con la versión `sha-manual` en la lista]
<img width="559" height="231" alt="E4-04a" src="https://github.com/user-attachments/assets/93341aeb-8459-46e4-bf97-0a851b338ddf" />
 
<img width="873" height="663" alt="E4-04b" src="https://github.com/user-attachments/assets/e555ffcb-c6f6-4f81-a1d2-7109aa7b2daa" />

**Intento de reversión.** *Actions → CD → Run workflow* con el tag `sha-manual`. El job **Reversión manual** falla en el paso **Verificar la firma de la imagen** y la imagen **no se despliega**:

```text
FIRMA NO VÁLIDA: ghcr.io/jasub-sastre/devsecopsworkshop:sha-manual no fue firmada por el workflow cd.yml de jasub-sastre/DevSecOpsWorkshop. No se despliega.
```

Los pasos anteriores (descargar el código, validar el tag, iniciar sesión en GHCR) pasaron; los siguientes no se ejecutaron. Esta ejecución roja es **intencional** y forma parte del ejercicio.

[CAPTURA E4-05: ejecución de CD (`workflow_dispatch`) con el job `Reversión manual` en rojo y el log del paso `Verificar la firma de la imagen` con `FIRMA NO VÁLIDA`]
<img width="1285" height="655" alt="E4-05" src="https://github.com/user-attachments/assets/29eb5cbb-542c-468a-8735-f2ec69dbd13f" />

**Qué demuestra.** La imagen de `sha-manual` pasaría un escaneo de vulnerabilidades, porque en sí no tiene nada malo. Lo que la delata es que no la firmó el workflow `cd.yml` de este repositorio. Una reversión también es un despliegue, así que pasa por la misma verificación: no se convierte en una puerta trasera para imágenes sin firmar. El escaneo mira *qué contiene* la imagen; la firma comprueba *quién la construyó*.

**Limpieza.** Al terminar:
- Cerré la sesión de Docker (`docker logout ghcr.io`).
- Borré la versión `sha-manual` desde *Package settings → Manage versions*.
- Revoqué el token personal (Settings → Developer settings → Personal access tokens).

El token duró unos minutos y ya no existe, así que su filtración no tendría efecto.

[CAPTURA E4-06: (a) lista de versiones del paquete sin `sha-manual` y (b) pantalla de tokens con el token `ejercicio6-temporal` eliminado]
<img width="815" height="655" alt="E4-06a" src="https://github.com/user-attachments/assets/e45f39ec-26fe-4af7-a624-e2adc82d7c77" />

<img width="1168" height="427" alt="E4-06b" src="https://github.com/user-attachments/assets/1602bb65-ae2a-434f-8c19-47fa6c4ad19c" />


## 3. Métricas DORA

**Qué son.** DORA mide el desempeño de entrega con cuatro números. El workflow `dora.yml` los calcula con `scripts/metricas-dora.sh`, que lee el historial de `cd.yml` en la API de GitHub. Cuenta como "despliegue" cada ejecución del job **Desplegar y verificar** disparada por un push a `main` o por un tag `vX.Y.Z`. La reversión manual no se cuenta.

*Actions → Métricas DORA → Run workflow* (corre solo los lunes a las 7:00 hora de Colombia).

<img width="1000" height="608" alt="E4-07" src="https://github.com/user-attachments/assets/c9d96114-9964-4889-81bb-aa5cacee688e" />

| Métrica | Valor |
|---|---|
| Despliegues revisados | 5 (4 exitosos, 1 fallido) |
| Frecuencia de despliegue | 4 despliegues exitosos por semana |
| Tiempo de espera de los cambios (mediana) | 10 min |
| Tasa de fallos de los cambios | 20 % |
| Tiempo de restauración (mediana) | 24 min |

### Cómo leer cada valor

- **Frecuencia (4 por semana).** Los 5 despliegues ocurrieron en un par de días. El script nunca divide por menos de una semana, así que el número es en realidad "4 despliegues exitosos en la primera semana de vida del pipeline". Con más semanas de historial el promedio sería otro. Se lee como tendencia, no como meta.
- **Tiempo de espera (10 min).** Va desde el commit hasta que su versión queda desplegada y verificada. Incluye el pipeline completo: CI, publicación y firma de la imagen, despliegue en el runner, prueba de humo y prueba de carga del SLO. Es corto porque el pipeline está automatizado de punta a punta y porque el commit que se mide es el de fusión del Pull Request, no el primer commit de la rama.
- **Tasa de fallos (20 %).** Es 1 de 5: el despliegue del Ejercicio 5 (PR #12), que pasó los cinco checks del Pull Request pero incumplió el SLO (p95 = 768.68 ms frente a un umbral de 500 ms). Los checks de un PR no miden tiempo; solo la prueba de carga posterior al despliegue lo detectó.
- **Tiempo de restauración (24 min).** Va desde ese despliegue fallido hasta el siguiente exitoso, que fue el del PR de reversión (#13, ejecución CD #12). La reversión automática devolvió el servicio a la versión anterior en el mismo job, antes de que existiera el PR; la métrica, en cambio, cuenta hasta que la rama `main` volvió a quedar sana, por eso es más conservadora que el tiempo real sin servicio.

### Para discutir (preguntas del README)

**¿Qué métrica empeora si se sube el umbral de cobertura y el pipeline tarda más?** El tiempo de espera de los cambios: cada minuto extra del pipeline se suma de punta a punta. También bajaría la frecuencia si los equipos agrupan cambios para no esperar. A cambio, la tasa de fallos podría bajar si ese umbral atrapa errores antes.

**¿Cuál mejora si la prueba de carga detecta en el pipeline un problema que antes llegaba a producción?** El tiempo de restauración: la detección y la reversión son automáticas y duran minutos, en lugar de esperar a que alguien lo note. El problema deja de llegar a usuarios de forma prolongada. Aun así, ese despliegue fallido cuenta en la tasa de fallos: la métrica mide cuántos cambios fallan, no cuánto daño hicieron.

> Con solo 5 despliegues un único fallo mueve la tasa 20 puntos; estos valores son una foto del taller, no una conclusión estadística.