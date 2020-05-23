# Descripción

Ghost es un CMS escrito en Node JS orientado en la simplicidad, performance y utilizando las herramientas que los desarrolladores prefieren.

Página: https://ghost.org/

Repositorio: https://github.com/TryGhost/Ghost

# Contexto de ejecución 

## Tiempo disponible para pruebas: 

* 8 horas semanales de 1 persona. 

## Recursos del proyecto: 

* Maquina local Mac
* Código fuente
* Base de datos
 
# Objetivos del proceso de pruebas.  

Realizar pruebas e2e de las funcionalidades Core + nuevas pruebas introducidas en este sprint. <br/>
Realizar las pruebas en dos proveedores diferentes: Cypress y Puppeteer.<br/>
Realizar pruebas exploratorias.<br/>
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
* Eliminar página
* Navegar por los POST
* Crear Post
* Editar Post
* Eliminar Post
* Navegar por los TAGS
* Crear Tag
* Editar Tag
* Eliminar Tag

**Sprint 5:**
* Editar página con diferente alfabeto
* Editar página con markdown
* Editar Post con acentos
* Configuración general de la aplicación
* Cambio de password

# Tipos y niveles de pruebas 

| Nivel de prueba  | Tipo de prueba  |
|---|---|
| Pruebas de aceptación   | Pruebas exploratorias  |
| Pruebas de aceptación   | Pruebas E2E  |
