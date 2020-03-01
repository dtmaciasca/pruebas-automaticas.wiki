En esta página se muestra el proceso de instalación y pasos necesarios para hacer correr las dos aplicaciones estudiadas.

* [Ghost](#ghost)
* [Wikipedia](#wikipedia)
* [GNUCash](#gnucash)

# Ghost

A continuación mostramos los pasos necesarios para instalar Ghost directamente desde el código fuente. Esta guía se basa en los pasos de la [guía oficial](https://ghost.org/docs/install/source/).

## Prerrequisitos

* Node.js (Versión 12.10.0)
* Yarn
* knex-migrator
* grunt-cli
* ember-cli bower

Los últimos tres paquetes se pueden instalar directamente con Yarn utilizando el siguiente comando:

~~~~
yarn global add knex-migrator grunt-cli ember-cli bower
~~~~

## Código fuente

El código fuente se encuentra en un repositorio público en Github. Se puede clonar del siguiente link.

~~~~
https://github.com/TryGhost/Ghost.git
~~~~

## Setup e Instalación

Ghost viene con un script de instalación que instala dependencias, inicializa la base de datos, configura los git hooks, inicializa submodulos, y corre un primer build de Admin. Para hacer esto se corre el siguiente comando la primera vez que el programa es instalado:

~~~~
yarn setup
~~~~

## Correr Ghost

Para inicializar Ghost en modo Development, se corre el siguiente comando. Esto deja corriendo el programa en la siguiente dirección http://localhost:2368/.

~~~~
grunt dev
~~~~

_Nota: Para acceder al administrador de Ghost, se debe navegar a la siguiente dirección: http://localhost:2368/ghost_

## Correr pruebas de servidor

~~~~
grunt test-all
# Run all tests

grunt test-unit
# Run unit tests

grunt test-acceptance
# Run acceptance tests

grunt test-regression
# Run regression tests

grunt test:path/to/test.js
# Run a single test

grunt lint
# Make sure your code doesn't suck
~~~~

## Correr pruebas de cliente

~~~~
ember test
# Run all tests in Chrome + Firefox

ember test --server
# Run all tests, leave results open, and watch for changes

ember test -f 'gh-my-component'
# Run tests where `describe()` or `it()` matches supplied argument
# Note: Case sensitive

ember test --launch=chrome
# Run all tests in Chrome only

ember test -s -f 'Acceptance: Settings - General' --launch=chrome
# Most useful test comment for continuous local development
# Targets specific test of area being worked on
# Only using Chrome to keep resource usage minimal
~~~~

# Wikipedia

A continuación mostramos los pasos para instalar la aplicación Wikipedia (Android) en un ambiente de desarrollo. 

## Prerrequisitos
* JDK 8
* Android Studio

## Código fuente 

El código fuente se encuentra en un repositorio público en Github. Se puede clonar con SSH

~~~~
git clone git@github.com:wikimedia/apps-android-wikipedia.git
~~~~

o anónimamente:

~~~~
git clone https://github.com/wikimedia/apps-android-wikipedia.git
~~~~

## Setup e Instalación

Abrir el proyecto descargado con Android Studio, seleccionar "Open an existing Android Studio Project" en la pagina principal de Android y seleccionar el repositorio descargado.

## Ejecutar aplicación

Para poder ejecutarlo se necesita tener configurado un emulador o tener conectado un dispositivo android en el que se va a ejecutar la aplicación. Dar clic en Run App. 

![](https://www.lucidchart.com/publicSegments/view/557b9baf-b4c8-43a5-84af-486fe1fc6356/image.png)

## Pruebas 

El código soporta dos tipos de pruebas:
* JVM Junit 
* Instrumentación de Android (en dispositivo)

Lineas de comando usadas:
* JVM Junit
~~~~
./gradlew testDevDebug
~~~~
* Instrumentación de Android 
~~~~
./gradlew connectedDevDebugAndroidTest
~~~~
* Ambos
~~~~
./gradlew testAllDevDebug
~~~~

### Ejecución de las pruebas desde Android Studio

**Configuración:**

* JVM JUnit

Clic en Run -> Edit Configurations... <br/>
Clic Add New Configuration (a large plus icon) y seleccionar Android JUnit.<br/>
Nombre de la configuración.<br/>
Seleccionar tipo de Test como All in the package.<br/>
Seleccionar el paquete org.wikipedia.<br/>
Asegurarse de que el Working directory este seleccionando $MODULE_DIR$.<br/>
Seleccione en Use classpath of module la app.<br/>

![](https://upload.wikimedia.org/wikipedia/commons/thumb/6/64/JUnit-Setup-AndroidStudio2.3.3.png/1280px-JUnit-Setup-AndroidStudio2.3.3.png)

* Instrumentacon de Android

![](https://upload.wikimedia.org/wikipedia/mediawiki/thumb/8/8f/Android-studio-run-configuration-instrumentation-tests.png/600px-Android-studio-run-configuration-instrumentation-tests.png)

* Todos los Test <br/>
![](https://upload.wikimedia.org/wikipedia/mediawiki/thumb/7/79/Android-studio-run-configuration-test-all.png/600px-Android-studio-run-configuration-test-all.png)

# GNUCash

A continuación mostramos los pasos para instalar la aplicación GNUCash (Android) en un ambiente de desarrollo.

## Prerrequisitos

* Android SDK
* Android Studio

## Código fuente

El código fuente se encuentra en un repositorio público en Github. Se puede clonar del siguiente link.
~~~~
https://github.com/codinguser/gnucash-android.git
~~~~

## Setup e Instalación
### Gradle

Configurar la variable de entorno de la locación del SDK

~~~~
export ANDROID_HOME=/home/<user>/tools/android-sdk
~~~~

Ejecutar el siguiente comando dentro de la carpeta del proyecto. Esta construye el proyecto y lo instala en el dispositivo Android conectado o en el emulador en ejecución.

La aplicación esta configurada para permitir la instalación en una versión de desarrollo y producción en manera paralela.

### Android Studio

Importar el proyecto en Android Studio, para ello se debe hacer lo siguiente:
* Abrir ~~~~ File ~~~~
* Importar proyecto
* Seleccionar ~~~~ build.gradle ~~~~ que se encuentra en el directorio del proyecto
* Clic ~~~~ OK ~~~~




