# Reflexión final

## 1. ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?

La diferencia entre SAST y SCA radica principalmente en qué es lo que analiza cada uno. SAST analiza más bien el código de mi aplicación; en el caso de Minecraft serían mis archivos de Java, para ver si tienen alguna vulnerabilidad. SCA analiza más bien las dependencias o las librerías, es decir, código de terceros del cual depende mi proyecto. En el caso de mi proyecto, estaría escaneando dependencias como LibGDX, JUnit Jupiter y las de Maven.
Y el escaneo de imagen lo que hace es evaluar como tal toda el sistema operativo ya empaquetado.

## 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Existe una carpeta Git que me guarda todos los cambios que he hecho, dependiendo de lo que yo haya hecho commit. Puede que yo haya removido algunos secretos, como claves o variables importantes, de mi programa actual y de los archivos actuales, pero algunos de esos secretos pueden quedarse en el historial de Git. Si alguna persona encuentra una vulnerabilidad hacia esa carpeta, esos secretos van a seguir expuestos aunque no estén en mi código actual.

## 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecerían?

No se trata de que la imagen sea menos importante en términos de seguridad, sino que es más bien una decisión estratégica para evitar falsos positivos a la hora de desarrollar los pipelines. Además, en el caso de una dependencia, si alguien encuentra una vulnerabilidad en ella, se estaría metiendo directamente a la lógica de mi programa.
No lo endureceríamos en nuestro proyecto.

## 4. ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigaron?

Los riesgos que introducen el runner local es que si alguien logra acceder a ese runner, podría llegar a tener control de la máquina local con los secretos del despliegue y Docker y cosas así que están en la máquina local. Ese riesgo no estaría tan presente en una máquina de externa como de GitHub.

## 5. ¿Qué tendrían que cambiar para pasar de despliegue continuo a entrega continua?

Para pasar de despliegue continuo a entrega continua, lo que deberíamos hacer es algo muy simple: cambiar para que sea requerida una revisión por una persona, y que cuando hayan pasado todos los tests, todos los SLO y todo lo demás, ya se despliegue automáticamente.

## 6. ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?

Entonces, lo que pasa es que el escaneo de imagen solo comprueba que el contenido de la imagen no tenga vulnerabilidades conocidas. Pero el problema es que, ¿qué tal que alguien logre colocar una imagen con un contenido malicioso? Entonces, los tests solo mirarían que no tiene vulnerabilidades, pero no se darían cuenta que tiene un contenido malicioso. Entonces, ¿qué pasa? Verificando la imagen, es como una firma, perdón, verificando la firma de la imagen, puedo reconocer y auditar que la imagen fue construida por el pipeline, no por nadie más.