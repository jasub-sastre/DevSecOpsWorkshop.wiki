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