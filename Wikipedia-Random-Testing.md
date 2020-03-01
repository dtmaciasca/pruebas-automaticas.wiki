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

Wikipedia debe ser capáz de aguantar una prueba random utilizando la técnica de "Monkey". Un monkey que se ejecuta desde el adb que provee Android Studio.

# Funcionalidades a probar 

Realizar pruebas aleatoriamente con el siguiente comando:

~~~
$ adb shell monkey -p org.wikipedia.alpha -v 10000
~~~

# Tipos y niveles de pruebas

| Nivel de prueba  | Tipo de prueba  |
|---|---|
| Pruebas de sistema   | Monkey testing  |