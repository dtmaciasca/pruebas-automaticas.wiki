# Descripción de la app

Ghost es un CMS escrito en Node JS orientado en la simplicidad, performance y utilizando las herramientas que los desarrolladores prefieren.

**Página**: https://ghost.org/

**Repositorio**: https://github.com/TryGhost/Ghost

# Contexto de ejecución 

## Tiempo disponible para pruebas: 

* 8 horas semanales de 2 personas. 

## Recursos del proyecto: 

* Maquina local windows y Mac
* Código fuente
* Base de datos
 
# Objetivos del proceso de pruebas.

Ghost permite correr la aplicación localmente tal como se explica en nuestra [guía](https://github.com/dtmaciasca/pruebas-automaticas/wiki/Setup-aplicaciones-y-ambiente). Por lo mismo, tenemos acceso a todos los recursos con los que cuenta el programa: Base de datos, código fuente (con pruebas unitarias), y todas las dependencias. Inicialmente se espera tener pruebas exploratorias, para conocer el sistema, aunque pruebas unitarias también pueden ser ejecutadas ya que se cuenta con el código correspondiente.

# Funcionalidades a probar 

Tipos y niveles de pruebas a realizar, de acuerdo con los elementos anteriores descritos en la estrategia:  

* Depliegue de página de preview
* Login
* Creación de usuario
* Búsqueda de _posts_ y _páginas_
* Control de acceso de usuario creado con diferentes permisos
* Creación y visualización de _post_ nuevo
* Modificación y visualización de _post_ previamente creado
* Creación y visualización de _página_ nueva
* Modificación y visualización de _página_ previamente creada
* Creación de _tags_ (Regular, Primario, e interno)
* Modificación y visualización de _páginas_ y _posts_ con nuevos _tags_

# Tipos y niveles de pruebas 

**Nivel de prueba:** Pruebas de aceptación 
**Tipo de prueba:** Pruebas exploratorias

**Nivel de prueba:** Pruebas de unidad 
**Tipo de prueba:** Pruebas unitarias