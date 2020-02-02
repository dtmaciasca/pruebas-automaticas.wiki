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

Los últimos tres paquetes se pueden instalar directamente de Yarn utilizando el siguiente comando:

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

## Wikipedia