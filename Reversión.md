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