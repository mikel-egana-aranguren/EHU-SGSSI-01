# Laboratorio: DevOps

## Requisitos previos

- Máquina GNU/Linux: portátil, máquina virtual, o PC laboratorio (Entrar con credencial LDAP, solo usar usuario `lsi` si es necesario, mediante el comando `su - lsi`).
- Editor de código. En Visual Studio Code, pulsando ctrl+mayus+v renderiza este archivo de manera amigable (Sobre todo para imágenes).
- Repositorio GitHub de asignatura: puedes subir los programas desarrollados en el laboratorio.
- Conocimiento básico de Git y GitHub (ver laboratorio de Git).
- Proyecto Java con Maven (ver laboratorio de Maven).

## DevOps

DevOps es una metodología que combina desarrollo (Dev) y operaciones (Ops) para automatizar y mejorar el ciclo de vida del software. El objetivo es entregar código de calidad de forma rápida, confiable y continua mediante la automatización de procesos. Sus elementos básicos son:

- **Integración Continua (CI)**: automatización de la compilación, pruebas y análisis de código cada vez que se hacen cambios.
- **Entrega Continua (CD)**: automatización del despliegue de código a entornos de producción de forma segura y controlada.
- **Pipeline**: secuencia de pasos automatizados que ejecutan las tareas CI/CD.
- **Workflow**: descripción de cómo se ejecuta el pipeline (cuándo se activa, qué pasos ejecuta, en qué orden).
- **Artifact**: resultado de la construcción del proyecto (código compilado, empaquetado, listo para desplegar).
- **Automatización**: eliminación de tareas manuales repetitivas y propensas a errores.

## GitHub Actions

GitHub Actions es el servicio de CI/CD nativo de GitHub que permite automatizar workflows directamente en tu repositorio. Es una herramienta gratuita (con límites para repositorios públicos) que se integra perfectamente con Git y el flujo de desarrollo.

Conceptos básicos:

- **Workflow**: archivo YAML que define la automatización, almacenado en `.github/workflows/`.
- **Event**: evento que dispara el workflow (push, pull request, schedule, manual, etc.).
- **Job**: conjunto de pasos que se ejecutan en una máquina virtual o contenedor.
- **Step**: tarea individual dentro de un job (ejecutar comandos, usar acciones, etc.).
- **Action**: componente reutilizable que realiza una tarea específica.
- **Runner**: máquina virtual proporcionada por GitHub (ubuntu-latest, windows-latest, etc.) donde se ejecutan los jobs.

## Configuración inicial de GitHub Actions

No necesita instalación; GitHub Actions está integrado en todos los repositorios de GitHub. Para crear un workflow:

1. En tu repositorio GitHub, navega a `Settings > Actions > General` para verificar que GitHub Actions está habilitado.
2. Crea la carpeta `.github/workflows/` en tu repositorio (si no existe).
3. Dentro de esa carpeta, crea un archivo YAML con el nombre del workflow.

Ejemplo: crear un archivo `.github/workflows/ci.yml`.

## Estructura básica de un Workflow

Un archivo de workflow YAML tiene esta estructura:

```yaml
name: CI Pipeline
on:
  push:
    branches: [ develop, main ]
  pull_request:
    branches: [ develop, main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK
        uses: actions/setup-java@v3
        with:
          java-version: '11'
      - name: Compile
        run: mvn compile
      - name: Run tests
        run: mvn test
      - name: Build package
        run: mvn package
```

Elementos principales:

- `name`: nombre del workflow (se muestra en GitHub).
- `on`: eventos que disparan el workflow (push, pull_request, schedule, manual, etc.).
- `jobs`: conjunto de jobs que se ejecutan (pueden ser secuenciales o en paralelo).
- `runs-on`: sistema operativo donde se ejecuta el job.
- `steps`: lista de pasos que se ejecutan en orden.
- `uses`: utiliza una acción predefinida.
- `run`: ejecuta comandos de shell.
- `with`: parámetros para una acción.

## Workflow típico: CI para un proyecto Java

Un pipeline CI típico para un proyecto Maven que compila, prueba y empaqueta:

```yaml
name: Java CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK 11
      uses: actions/setup-java@v3
      with:
        java-version: '11'
        distribution: 'temurin'
    
    - name: Cache Maven packages
      uses: actions/cache@v3
      with:
        path: ~/.m2
        key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
        restore-keys: ${{ runner.os }}-m2
    
    - name: Compile with Maven
      run: mvn clean compile
    
    - name: Run tests
      run: mvn test
    
    - name: Build JAR
      run: mvn package
```

Este workflow:

1. Se dispara cuando hay un push a `main` o se abre un pull request.
2. Configura JDK 11.
3. Cachea las dependencias Maven para acelerar builds posteriores.
4. Compila, prueba y empaqueta el proyecto.

## Ejercicio práctico: Crear un workflow CI

1. Ve a tu repositorio GitHub (el que creaste en el laboratorio de Git).
2. Crea la carpeta `.github/workflows/` en la rama principal:

```bash
$ mkdir -p .github/workflows
```

3. Crea un archivo `.github/workflows/java-ci.yml` con el contenido del workflow anterior.
4. Copia `pom.xml` y `src/` del laboratorio sobre Maven.
5. Realiza un commit y push:

```bash
$ git add .github/workflows/java-ci.yml pom.xml src/
$ git commit -m "Add GitHub Actions CI workflow"
$ git push
```

6. Ve a la pestaña "Actions" en tu repositorio GitHub para ver cómo se ejecuta el workflow.
7. Verifica que el workflow se completa correctamente.

![GitHub actions](github-actions.png)

## Triggers avanzados

Además de `push` y `pull_request`, hay otros eventos que pueden disparar workflows:

Disparar según calendario (cron):

```yaml
on:
  schedule:
    - cron: '0 2 * * *'  # Ejecuta diariamente a las 2 AM UTC
```

Disparar manualmente desde GitHub:

```yaml
on:
  workflow_dispatch:
```

Disparar al crear una release:

```yaml
on:
  release:
    types: [published]
```

Disparar solo en carpetas específicas:

```yaml
on:
  push:
    paths:
      - 'src/**'
      - 'pom.xml'
```

## Acciones útiles

GitHub proporciona muchas acciones reutilizables. Algunas de las más comunes:

- `actions/checkout@v3`: descarga el código del repositorio.
- `actions/setup-java@v3`: configura Java en el runner.
- `actions/setup-python@v4`: configura Python en el runner.
- `actions/cache@v3`: cachea dependencias para acelerar builds.
- `actions/upload-artifact@v3`: sube archivos generados (logs, reportes, etc.).
- `actions/download-artifact@v3`: descarga artefactos generados.
- `codecov/codecov-action@v3`: envía reportes de cobertura de código a Codecov.

Puedes buscar más acciones en [GitHub Marketplace](https://github.com/marketplace?type=actions).

## Notificaciones y reportes

Los workflows pueden generar reportes (cobertura de código, análisis estático, etc.). Para ver los resultados:

1. En la pestaña "Actions" de tu repositorio, selecciona un workflow ejecutado.
2. Haz clic en el job `build`.
3. Verás los logs de cada step.
4. Si el workflow genera artefactos, puedes descargarlos desde la sección "Artifacts".

## Ramas y protección

Es común proteger la rama `main` para que solo se pueda hacer merge si el workflow CI pasa:

1. Ve a tu repositorio GitHub.
2. Navega a `Settings > Branches`.
3. Selecciona `main` como rama protegida.
4. Marca "Require status checks to pass before merging".
5. Selecciona el workflow que debe pasar (por ejemplo, `build`).

Ahora no podrás hacer merge a `main` sin que el workflow CI se ejecute correctamente.

## Integración con Maven y GitFlow

En un proyecto Maven con GitFlow:

- El workflow se dispara en pushes a `develop` y `main`.
- En `develop`: compila, prueba y verifica la cobertura.
- En `main`: compila, prueba y genera un artefacto final.

Ejemplo de workflow parametrizado por rama:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-java@v3
        with:
          java-version: '11'
      - run: mvn clean install
      
      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: test-results
          path: target/surefire-reports/
```

## Más información

[GitHub Actions Documentation](https://docs.github.com/en/actions).

[GitHub Actions Quickstart](https://docs.github.com/en/actions/quickstart).

[GitHub Actions Examples](https://github.com/actions/starter-workflows).

[DevOps Handbook](https://itrevolution.com/the-devops-handbook/).

[Continuous Integration Best Practices](https://martinfowler.com/articles/continuousIntegration.html).