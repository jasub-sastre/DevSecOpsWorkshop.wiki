## 1. Pruebas y cobertura del dominio

Antes de revisar la arquitectura, el pipeline comprueba que el código compila y que las pruebas pasan. Lo ejecutamos en local con el mismo comando que usa el job `Build, pruebas, cobertura y arquitectura`:

```sh
mvn -B verify
```

Este comando hace tres cosas en orden:

1. **Pruebas unitarias (surefire):** 60 pruebas sobre el dominio, la aplicación y el controlador. Resultado: 60 ejecutadas, 0 fallos.
2. **Pruebas de integración (failsafe):** 4 pruebas contra un PostgreSQL real que Testcontainers levanta en Docker. Resultado: 4 ejecutadas, 0 fallos.
3. **Umbral de cobertura (JaCoCo):** el build falla si la cobertura de líneas del paquete `dominio` baja de **80 %**. El enunciado exige al menos 70 %; el repositorio usa 80 % porque el dominio es pequeño y concentra las reglas de negocio. El umbral vive en el `pom.xml` (`jacoco.cobertura.dominio`), no en la configuración de GitHub, así que el resultado es el mismo en nuestra máquina y en el pipeline.

**Resultado en nuestra máquina:** `BUILD SUCCESS`, `All coverage checks have been met` y una cobertura del paquete `dominio` del **100 %**.

[CAPTURA E1-02: final de `mvn -B verify` con "Tests run: 60", "Tests run: 4", "All coverage checks have been met" y "BUILD SUCCESS"]
<img width="567" height="221" alt="E1-02x" src="https://github.com/user-attachments/assets/ceb557df-896a-4969-ab6b-8651360b6469" />

<img width="565" height="135" alt="E1-02a" src="https://github.com/user-attachments/assets/6702c797-521c-4a6b-aee2-fd155122b94e" />

.
<img width="563" height="365" alt="E1-02b" src="https://github.com/user-attachments/assets/0921d659-a8e5-4442-af6b-875140178701" />


<img width="1143" height="216" alt="E1-03-Jacoco-dominio" src="https://github.com/user-attachments/assets/7906865b-ae99-45fc-9358-0bcb0f8bad4e" />

**Por qué importa:** el umbral de cobertura es un *quality gate*: una condición que un cambio debe cumplir para seguir avanzando. Si alguien borra pruebas o agrega reglas de negocio sin probarlas, la cobertura baja y el pipeline se detiene antes de llegar a `main`.