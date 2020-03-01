# Descripción de la app

Ghost es un CMS escrito en Node JS orientado en la simplicidad, performance y utilizando las herramientas que los desarrolladores prefieren.

**Página**: https://ghost.org/

**Repositorio**: https://github.com/TryGhost/Ghost

# Contexto de ejecución 

## Tiempo disponible para pruebas: 

* 8 horas semanales de 2 personas. 

## Recursos del proyecto: 

* Máquina local windows y Mac
* Código fuente
* Base de datos
 
# Objetivos del proceso de pruebas.

Ghost debe ser capáz de aguantar una prueba random utilizando la técnica de "Monkey". Un monkey es desarrollado en Cypress en donde primero se loguea al sistema, como usuario _owner_ para luego proceder a realizar acciones al azar.

# Funcionalidades a probar 

Se desarrolla una prueba en Cypress que ejecuta de manera aleatoria los siguientes elementos:

* Anchor tags
* Botones
* Texto
* Selectores

# Tipos y niveles de pruebas

| Nivel de prueba  | Tipo de prueba  |
|---|---|
| Pruebas de sistema   | Monkey testing  |