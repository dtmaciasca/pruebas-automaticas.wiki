# Setup aplicaciones y ambiente

En esta página se muestra el proceso de instalación y pasos necesarios para hacer correr las dos aplicaciones estudiadas.

* [Ghost](#ghost)
* [Wikipedia](#wikipedia)

## Ghost

A continuación mostramos los pasos necesarios para instalar Ghost directamente desde el código fuente. Esta guía se basa en los pasos de la [guía oficial](https://ghost.org/docs/install/source/).

### Prerequisitos

* Node.js (Versión 12.10.0)
* Yarn
* knex-migrator
* grunt-cli
* ember-cli bower

Los últimos tres paquetes se pueden instalar directamente con Yarn utilizando el siguiente comando:

~~~~
yarn global add knex-migrator grunt-cli ember-cli bower
~~~~

### Código fuente

El código fuente se encuentra en un repositorio público en Github. Se puede clonar del siguiente link.

~~~~
https://github.com/TryGhost/Ghost.git
~~~~

### Setup e Instalación

Ghost viene con un script de instalación que instala dependencias, inicializa la base de datos, configura los git hooks, inicializa submodulos, y corre un primer build de Admin. Para hacer esto se corre el siguiente comando la primera vez que el programa es instalado:

~~~~
yarn setup
~~~~

### Correr Ghost

Para inicializar Ghost en modo Development, se corre el siguiente comando. Esto deja corriendo el programa en la siguiente dirección http://localhost:2368/.

~~~~
grunt dev
~~~~

_Nota: Para acceder al administrador de Ghost, se debe navegar a la siguiente dirección: http://localhost:2368/ghost_

### Correr pruebas de servidor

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

### Correr pruebas de cliente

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

## Wikipedia