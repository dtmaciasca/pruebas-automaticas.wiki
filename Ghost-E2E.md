# Descripción

Ghost es un CMS escrito en Node JS orientado en la simplicidad, performance y utilizando las herramientas que los desarrolladores prefieren.

Página: https://ghost.org/

Repositorio: https://github.com/TryGhost/Ghost

# Contexto de ejecución 

## Tiempo disponible para pruebas: 

* 8 horas semanales de 3 personas. 

## Recursos del proyecto: 

* Maquina local windows y 2 Mac
* Código fuente
* Base de datos
 
# Objetivos del proceso de pruebas.  

Realizar pruebas e2e de las funcionalidades Core. <br/>
Realizar las pruebas en dos proveedores diferentes: Cypress y Puppeteer.<br/>
Conocer el flujo de las funcionalidades principales.

# Funcionalidades a probar 

Tipos de pruebas que se realizaron con los elementos anteriores descritos en la estrategia:  

## Cypress

* Registro
* Login
* Crear/Publicar Post
* Modificar Post
* Visualizar un Post
* Logout
* Crear/Publicar Página
* Desplegar vista previa
* Visualizar página creada
* Modificar página
* Visualizar página modificada

## Puppeteer

* Login
* Navegar por las páginas
* Crear página
* Editar página
* Editar página con diferente alfabeto (Sprint 5)
* Editar página con markdown (Sprint 5)
* Eliminar página
* Navegar por los POST
* Crear Post
* Editar Post
* Editar Post con acentos (Sprint 5)
* Eliminar Post
* Navegar por los TAGS
* Crear Tag
* Editar Tag
* Eliminar Tag
* Configuración general de la aplicación (Sprint 5)
* Cambio de password (Sprint 5)

# Tipos y niveles de pruebas 

**Nivel de prueba:** Pruebas de aceptación 

**Tipo de prueba:** Pruebas E2E 