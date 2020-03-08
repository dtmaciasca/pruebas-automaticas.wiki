# Descripción de la app

Wikipedia es una es una enciclopedia libre de varios idiomas y que se puede editar de manera colaborativa donde han redactado más de 2000 millones de artículos. Esta para IPhone y Android pero la versión que vamos a probar es la de Android, este es compatible con las versiones 4.4 (Kitkat) y superiores. Actualmente hay dos versiones de la aplicación una estable y una beta.

# Contexto de ejecución 

## Tiempo disponible para pruebas: 

* 2 horas semanales 1 persona
* 8 horas semanales por máquina

## Recursos del proyecto: 

* Máquina local Mac
* Código fuente
* Emulador Android Studio
 
# Objetivos del proceso de pruebas.

Wikipedia debe ser capáz de aguantar una prueba random utilizando la técnica de "Monkey". Un monkey que se ejecuta desde el adb que provee Android Studio.
Probar el máximo de eventos que soporta la aplicación.

# Funcionalidades a probar 

Realizar pruebas aleatoriamente con el siguiente comando:

~~~
$ adb shell monkey -p org.wikipedia.alpha -v 10000
~~~

# Tipos y niveles de pruebas

| Nivel de prueba  | Tipo de prueba  |
|---|---|
| Pruebas de sistema   | Monkey testing  |