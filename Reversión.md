## 1. Reversión local

Una **reversión** (*rollback*) es volver a desplegar la versión anterior que sabemos que funciona. Es el plan B cuando una versión nueva falla. Con `scripts/rollback.sh` es un solo comando:

```sh
scripts/rollback.sh              # vuelve a la imagen guardada como "anterior"
scripts/rollback.sh reservas:v2  # o a la imagen que se indique (recomendado)
```

El script hace lo mismo que un despliegue normal con la imagen anterior y después ejecuta la prueba de humo. La reversión no depende de una persona que recuerde qué versión era la buena: el estado queda guardado en `~/.reservas-despliegue/`.

**Resultado en nuestra máquina:** con la v2 desplegada, `scripts/rollback.sh` mostró `Reversión a reservas:v1`, la v1 quedó saludable y la prueba de humo respondió la versión `1.0.0-v1`.

<img width="572" height="431" alt="E1-14" src="https://github.com/user-attachments/assets/a4a12f29-d60a-4378-82b4-cd3859437651" />

**Los datos se conservan:** la reversión cambia la imagen de la aplicación, no el volumen de PostgreSQL. En la prueba, el contenedor de la base de datos siguió corriendo sin reiniciarse.

### La prueba de humo también puede fallar

Una prueba que nunca falla no demuestra nada. Para comprobar que detecta una versión equivocada, le pedimos una versión que no está desplegada:

```sh
scripts/smoke-test.sh 9.9.9; echo "código de salida: $?"
```

Resultado: `PRUEBA DE HUMO FALLIDA: se esperaba la versión 9.9.9 y responde {"app":{"version":"1.0.0-v1"}}` y código de salida `1`. Ese código de salida distinto de cero es lo que, en el pipeline, hace fallar el job y activa la reversión automática.

<img width="568" height="54" alt="E1-15" src="https://github.com/user-attachments/assets/e72d994a-0e7d-4433-9a8c-e371cf84e99c" />

> **Nota:** esta es la reversión en la máquina local. La reversión desde GitHub (manual con *Run workflow* y automática si falla el SLO) se documenta en la fase de despliegue continuo.


## 2. Reversión manual desde GitHub
Se probó volver a una versión anterior desde *Actions → CD → Run workflow*, escribiendo el tag inmutable `sha-<commit>` de la versión anterior. El job `Reversión manual` valida el tag, **verifica la firma de esa imagen** (una reversión también es un despliegue, así que no puede ser un camino para una imagen sin firmar), la vuelve a desplegar y ejecuta la prueba de humo. Después `/actuator/info` mostró la versión anterior.

<img width="771" height="298" alt="E3-13" src="https://github.com/user-attachments/assets/01eddb5f-bc79-48d8-a6d0-a7d4ac64f3cf" />

<img width="1294" height="665" alt="E3-14" src="https://github.com/user-attachments/assets/77aaed7f-7d77-4fdf-8973-128b396fc186" />

[CAPTURA E3-15]
<img width="1056" height="474" alt="E3-15" src="https://github.com/user-attachments/assets/a9e62a2f-ed17-4f43-a185-55cf2eac231a" />

## 3. Reversión automática (Ejercicio 5)
Se agregó una demora de 600 ms en `ReservaController.listar` (PR #12). Las pruebas no miden tiempo, así que el PR pasó los cinco checks y se fusionó (commit `16b8feb`). Al desplegarse, el job `Desplegar y verificar` falló en *Prueba de carga del SLO*: **p95 = 768.68 ms** frente al umbral de 500 ms (0 % de errores). El paso `Reversión automática` volvió a la versión anterior y pasó su prueba de humo. La ejecución queda en rojo a propósito: la versión nueva no cumplió la verificación. Este es el único run rojo intencional del CD y no es un fallo no explicado.

<img width="1309" height="579" alt="E3-16" src="https://github.com/user-attachments/assets/f8570e9f-7744-49d1-847c-c82bad730003" />

<img width="1276" height="661" alt="E3-17" src="https://github.com/user-attachments/assets/4dadde4c-ceb4-4eba-9f70-2cd58c8a9008" />

[CAPTURA E3-18: /actuator/info con la versión anterior, tras la reversión automática]
<img width="1200" height="540" alt="E3-18 png" src="https://github.com/user-attachments/assets/638c13f2-93dd-4051-9cc1-bec25fef82c7" />

> Las capturas E3-15 y E3-18 muestran la misma salida porque ambas reversiones regresan a la misma imagen; cada una se demuestra con la ejecución del CD que la produjo.

### Corregir el código: revert
La reversión automática arregla producción, pero `main` seguía con el código lento. Se corrigió con un Pull Request que revierte el cambio: como el PR #12 entró con un commit de fusión, se usó `git revert -m 1 16b8feb` (PR #13, aprobado por otro miembro). El despliegue siguiente (CD #12) quedó en verde y redesplegó la versión 1.1.0.

<img width="1221" height="451" alt="E3-19a" src="https://github.com/user-attachments/assets/4746a7a1-a433-445e-bd88-4eee69bfba62" />

<img width="1280" height="463" alt="E3-19b" src="https://github.com/user-attachments/assets/f5148a27-6a16-45e1-ace0-212d41f8ce28" />
