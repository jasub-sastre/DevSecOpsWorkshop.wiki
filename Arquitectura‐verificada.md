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

## 2. Reglas de arquitectura con ArchUnit

El servicio sigue la **arquitectura hexagonal** (ADR-001): el dominio está en el centro y todo lo demás depende de él, nunca al revés. Para que esa decisión no se pierda con el tiempo, la convertimos en pruebas automáticas llamadas **funciones de aptitud** (*fitness functions*): pruebas que no verifican la lógica de negocio sino una propiedad de la arquitectura.

`ArquitecturaTest.java` contiene cuatro reglas:

| Regla | Qué verifica |
|---|---|
| `dominioNoDependeDeCapasExternas` | Ninguna clase de `dominio` usa `aplicacion`, `adaptadores` ni `configuracion`. |
| `dominioNoDependeDeFrameworks` | El dominio no usa Spring, JPA, Hibernate, Bean Validation ni Jackson. |
| `aplicacionSoloDependeDelDominioYDeSusPuertos` | La aplicación solo usa el dominio, sus puertos y `java.*`. |
| `adaptadoresAisladosEntreSi` | Los adaptadores dependen hacia adentro y no se conocen entre sí. |

Las ejecutamos solas con el mismo comando que usa el pipeline en su paso *Reglas de arquitectura*:

```sh
mvn -B test -Dtest=ArquitecturaTest -Dsurefire.failIfNoSpecifiedTests=false
```

**Resultado:** 4 pruebas ejecutadas, 0 fallos, `BUILD SUCCESS`.

<img width="569" height="132" alt="E1-04-archunitx" src="https://github.com/user-attachments/assets/90db19c6-7145-4ca1-8caa-84113ecb9f11" />

<img width="560" height="269" alt="E1-04-archunit" src="https://github.com/user-attachments/assets/de4aa48d-daef-4934-9e11-d4039d1ed7af" />

**Por qué importa:** una violación del diseño puede compilar y pasar todas las pruebas de negocio y aun así romper la arquitectura (por ejemplo, usar una utilidad de Spring dentro de `Reserva`). Estas reglas hacen que ese cambio detenga el pipeline. La ejecución en rojo y su corrección se documentan en la sección siguiente (Ejercicio 3).