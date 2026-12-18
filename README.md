# Kata 7
__Autora__: Elena Díaz Batista  

---

## 1. Objetivo de la entrega
El objetivo principal de esta kata es automatizar la integración y la entrega continua (CI/CD) de un proyecto
Java usando GitHub Actions. Para ello se define un workflow que, ante cada cambio en el repositorio, descarga
el código, prepara el entorno de Java, ejecuta los tests, empaqueta las aplicaciones y, cuando se sube un tag
de versión, publica automáticamente una release en GitHub con los JAR generados.  
Como base se reutiliza el cliente y el servicio de Fibonacci de la kata 5, organizados ahora como un proyecto
Maven multimódulo con tests unitarios y de integración.

---

## 2. Requisitos y configuración
### Dependencias y entorno de desarrollo
__JDK__: Oracle OpenJDK 25.0.1 (en GitHub Actions se usa Temurin 25)  
__IDE Recomendado__: IntelliJ IDEA  
__Sistema de Construcción__: Maven (proyecto multimódulo)  
__Sistema de Control de Versiones__: Git  
__Integración continua__: GitHub Actions  
__depencias usadas__: gson versión 2.14.0, javalin versión 7.2.4 y JUnit Jupiter versión 5.11.4  
__plugins de Maven__: maven-compiler-plugin 3.14.1, maven-surefire-plugin 3.5.4, maven-jar-plugin 3.4.2 y maven-shade-plugin 3.5.0

### Paquete base
El código fuente se encuentra en el paquete:   
kata5
- El cliente y el servicio cada uno tiene su propio paquete kata5

---

## 3. Estructura del proyecto y clases principales
### pom.xml (raíz)
- POM padre con packaging pom que agrupa los módulos fibonacci-service y fibonacci-client, fija Java 25 y la
  codificación UTF-8, y declara las versiones de los plugins de compilación y de tests

### applications/fibonacci-service
- __Clase Fibonacci__: calcula la serie de Fibonacci con n términos
- __Clase Webservice__: crea un servidor Javalin con un host y port pasados por parámetro, atiende las rutas
  / (devuelve la serie en JSON e indica la instancia en la cabecera X-Node) y /health, valida que n esté
  entre 0 y 47 (si no, responde 400) y registra el webservice en Consul
- __Clase Main__: crea e inicia un webservice con los argumentos
- __Tests__: FibonacciTest comprueba el cálculo de la serie y WebserviceTest comprueba las respuestas del
  servicio, el endpoint /health, el rechazo de entradas no válidas y el registro en Consul
- Se empaqueta con maven-shade-plugin para generar un JAR ejecutable con todas sus dependencias

### applications/fibonacci-client
- __Clase FibonacciClient__: construye la petición GET a /api/v1/fibonacci/ y muestra la respuesta indicando
  qué nodo la atendió
- __Clase Main__: hace requests sucesivos con un parámetro n aleatorio e imprime el resultado
- __Tests__: FibonacciClientTest comprueba la construcción de la petición y la salida para respuestas
  correctas y de error
- Se empaqueta con maven-jar-plugin indicando la clase principal

### .github/workflows/tests-and-release.yaml
- Workflow de GitHub Actions encargado de ejecutar los tests, empaquetar y publicar la release (se explica en
  el apartado 5)

---

## 4. Compilación y ejecución
### Desde IntelliJ IDEA
1. Abrir la carpeta raíz kata7 en IntelliJ IDEA.
2. Abrir la ventana de Maven y ejecutar test sobre el proyecto raíz para lanzar todos los tests.
3. Ejecutar package para generar los JAR en applications/fibonacci-service/target y
   applications/fibonacci-client/target.

### Desde terminal
* mvn test
* mvn package -DskipTests

Para ejecutar el cliente y el servicio junto a NGINX y Consul se siguen los mismos pasos que en la kata 5.

---

## 5. Workflow de GitHub Actions
El workflow "Tests y release" se encuentra en .github/workflows/tests-and-release.yaml

### Eventos que lo lanzan
- __push__ a la rama master
- __push de un tag__ que empiece por v (por ejemplo v1.0)
- __pull request__ hacia la rama master
- __workflow_dispatch__: ejecución manual desde la pestaña Actions de GitHub

### Job test
Se ejecuta en ubuntu-latest con permisos solo de lectura sobre el repositorio:
1. actions/checkout descarga el repositorio.
2. actions/setup-java instala Java 25 (distribución Temurin).
3. Ejecuta los tests con mvn test.
4. Genera los JAR con mvn package -DskipTests, sin repetir los tests.
5. actions/upload-artifact guarda los JAR como artefacto llamado distribution (si no se genera ningún JAR el
   job falla).

### Job release
- Depende del job test (needs: test), por lo que solo se ejecuta si los tests pasan.
- Solo se ejecuta cuando se sube un tag nuevo.
- Tiene permisos de escritura sobre el contenido del repositorio para poder crear la release.
1. actions/download-artifact descarga los JAR generados en el job test.
2. Con gh release create se publica una release con el nombre del tag, se adjuntan los JAR y se generan
   automáticamente las notas de la versión.

### Publicar una nueva versión
* git tag v1.0
* git push origin v1.0

---

## 6. Flujo Git
- __master__: rama principal; cada push o pull request hacia ella lanza los tests del workflow
- __test__: rama de trabajo usada para probar cambios y comprobar el workflow mediante pull request a master
- __v1.0__: tag de la primera versión, que genera la release con los JAR

---

## 7. Verificación de funcionamiento
La verificación se puede comprobar en la pestaña Actions del repositorio, donde aparecen las ejecuciones del
workflow con los jobs test y release, y en la sección Releases, donde aparece la versión publicada con los JAR
adjuntos.
