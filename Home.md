# Taller DevSecOps: Reservas de salas de estudio

Este Wiki documenta el trabajo del taller **DevSecOps**: construir la línea de ensamblaje automática (*pipeline*) que decide si un cambio en el código es seguro para llegar a producción.

**Objetivo:** un cambio llega a producción solo si compila, pasa las pruebas, respeta la arquitectura, no tiene vulnerabilidades conocidas, fue construido y firmado por el pipeline y cumple el SLO una vez desplegado. Si algo falla, el sistema vuelve solo a la versión anterior.

**Integrantes:** Jasub Sastre

## Contenido

| Página | Qué documenta |
|---|---|
| [El pipeline](El-pipeline) | Los jobs de CI y CD y cómo se relacionan con los scripts locales |
| [Arquitectura verificada](Arquitectura-verificada) | Cobertura, reglas ArchUnit y SLO |
| [Controles de seguridad](Controles-de-seguridad) | SAST, SCA, secretos, imagen y SBOM |
| [Despliegue](Despliegue) | Cómo se despliega, en local y desde GitHub |
| [Reversión](Reversion) | Cómo se vuelve a una versión anterior |
| [Cadena de suministro y desempeño](Cadena-de-suministro-y-desempeno) | Firma de la imagen y métricas DORA |
| [Reflexión final](Reflexion-final) | Reflexión técnica |