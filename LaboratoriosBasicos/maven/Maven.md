# Laboratorio: Maven

## Requisitos previos

- Máquina GNU/Linux: portátil, máquina virtual, o PC laboratorio (Entrar con credencial LDAP, solo usar usuario `lsi` si es necesario, mediante el comando `su - lsi`).
- Editor de código. En Visual Studio Code, pulsando ctrl+mayus+v renderiza este archivo de manera amigable (Sobre todo para imágenes).
- Repositorio GitHub de asignatura: puedes subir los programas desarrollados en el laboratorio.
- Java Development Kit (JDK): Maven requiere Java instalado en el sistema.

## Maven

Maven es una herramienta de gestión y construcción de proyectos Java que simplifica el ciclo de vida del desarrollo, basada en la automatización y la convención sobre la configuración. Sus elementos básicos son:

- **Project Object Model (POM)**: el archivo de configuración central `pom.xml` que describe el proyecto, sus dependencias y cómo construirlo.
- **Dependencias**: librerías externas que tu proyecto necesita (descargadas automáticamente desde repositorios remotos).
- **Repositorio remoto**: almacenes centralizados (como Maven Central) que contienen las dependencias.
- **Repositorio local**: caché en la máquina del desarrollador (normalmente en `~/.m2/repository/`) donde se descargan y almacenan las dependencias.
- **Artifact**: resultado de la construcción del proyecto (normalmente un archivo JAR, WAR, o similar).
- **Goal**: tarea específica que ejecuta Maven (compilar, probar, empaquetar, desplegar, etc.).
- **Lifecycle**: secuencia de fases que Maven ejecuta (clean, default, site).

## Instalación de Maven

Primero, verifica si Maven está instalado en tu sistema:

```bash
$ mvn --version
```

Si no está instalado, puedes instalarlo mediante el gestor de paquetes:

```bash
$ sudo -A apt update
$ sudo -A apt install maven
```

Verifica la instalación de nuevo para asegurar que todo está correctamente configurado.

## Creación de un proyecto Maven

Maven proporciona un arquetipo para crear un proyecto básico rápidamente. El arquetipo más común es `maven-archetype-quickstart`:

```bash
$ mvn archetype:generate -DgroupId=com.example -DartifactId=mi-primera-app -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```

Esto crea una estructura de directorios estándar:

```
mi-primera-app/
├── pom.xml
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/
│   │           └── example/
│   │               └── App.java
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── AppTest.java
```

Cambiar a la carpeta del proyecto:

```bash
$ cd mi-primera-app
```

## Estructura básica del POM

El archivo `pom.xml` es el corazón de un proyecto Maven. Un ejemplo mínimo:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.example</groupId>
  <artifactId>mi-primera-app</artifactId>
  <version>1.0-SNAPSHOT</version>

  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.13.2</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</project>
```

Los elementos principales son:

- `modelVersion`: versión del formato POM.
- `groupId`: identificador único del grupo u organización (similar al dominio inverso).
- `artifactId`: nombre único del proyecto dentro del grupo.
- `version`: versión actual del proyecto.
- `dependencies`: lista de librerías externas que el proyecto necesita.

## Comandos Maven principales

Maven utiliza un conjunto de comandos estándar. Los más comunes son:

Compilar el proyecto:

```bash
$ mvn compile
```

Ejecutar las pruebas unitarias:

```bash
$ mvn test
```

Crear el paquete (JAR, WAR, etc.):

```bash
$ mvn package
```

Instalar el artefacto en el repositorio local:

```bash
$ mvn install
```

Limpiar los artefactos generados:

```bash
$ mvn clean
```

Ejecutar varios objetivos en secuencia (ciclo completo):

```bash
$ mvn clean install
```

## Gestión de dependencias

Maven descarga automáticamente las dependencias declaradas en el `pom.xml` desde repositorios remotos. Para buscar dependencias, puedes usar:

- [Maven Central Repository](https://mvnrepository.com/)
- [Search Maven](https://central.sonatype.com/)

Una vez encontrada la dependencia, añádela a la sección `<dependencies>` del `pom.xml`. Por ejemplo, para agregar la librería `commons-lang3`:

```xml
<dependency>
  <groupId>org.apache.commons</groupId>
  <artifactId>commons-lang3</artifactId>
  <version>3.12.0</version>
</dependency>
```

Luego ejecuta:

```bash
$ mvn compile
```

Maven descargará automáticamente la dependencia y sus transitividades (dependencias de la dependencia).

Para probar la dependencia en `mi-primera-app/src/main/java/com/example/App.java`, importa el código:

```java
import org.apache.commons.lang3.StringUtils;
```

Añade código que reuse componentes de la librería:

```java
String texto = "  Hola Maven con commons-lang3  ";
        System.out.println( "Texto original: [" + texto + "]" );
        System.out.println( "Texto sin espacios (trim): [" + StringUtils.trim( texto ) + "]" );
        System.out.println( "¿Está vacío? " + StringUtils.isBlank( texto ) );
        System.out.println( "Invertido: " + StringUtils.reverse( StringUtils.trim( texto ) ) );
        System.out.println( "Capitalizado: " + StringUtils.capitalize( "maven" ) );
```

Para ejecutarlo:

```bash
mvn clean package
java -cp target/classes:$HOME/.m2/repository/org/apache/commons/commons-lang3/3.12.0/commons-lang3-3.12.0.jar com.example.App
```

Una de las librerías más utilizadas en aplicaciones Java es Apache Log4j, que permite registrar mensajes de depuración, información, advertencias y errores. Los sistemas de logging son fundamentales para diagnosticar problemas y monitorizar aplicaciones en producción. Añade la dependencia Log4j al pom.xml:

```xml
<dependencies>

    <dependency>
        <groupId>org.apache.logging.log4j</groupId>
        <artifactId>log4j-api</artifactId>
        <version>2.14.1</version>
    </dependency>

    <dependency>
        <groupId>org.apache.logging.log4j</groupId>
        <artifactId>log4j-core</artifactId>
        <version>2.14.1</version>
    </dependency>

</dependencies>
```

Añade el siqguiente código al programa (Tendrás que refactorizarlo):

```java
import org.apache.logging.log4j.LogManager; 
import org.apache.logging.log4j.Logger;

public class App {

private static final Logger logger = LogManager.getLogger(App.class);

  public static void main(String[] args) {

    logger.info("La aplicación se ha iniciado");

    String usuario = "alumno";

    logger.info("Usuario conectado: {}", usuario);

    logger.warn("Ejemplo de mensaje de advertencia");

    logger.error("Ejemplo de mensaje de error");
  }
}
```

Para ejecutar hay que añadir el jar de Log4j al classpath: 

```bash
$ mvn clean package
$ java -cp target/classes:\
$HOME/.m2/repository/org/apache/commons/commons-lang3/3.12.0/commons-lang3-3.12.0.jar:\
$HOME/.m2/repository/org/apache/logging/log4j/log4j-api/2.14.1/log4j-api-2.14.1.jar:\
$HOME/.m2/repository/org/apache/logging/log4j/log4j-core/2.14.1/log4j-core-2.14.1.jar \
com.example.App
```

## Más información

[Maven Official Documentation](https://maven.apache.org/).

[Maven in 5 Minutes](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html).

[Maven POM Reference](https://maven.apache.org/pom.html).

[Baeldung - Maven Guide](https://www.baeldung.com/maven).

