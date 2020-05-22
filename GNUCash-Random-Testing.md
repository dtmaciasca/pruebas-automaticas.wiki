# Descripción de la app

GNUCash es una aplicación móvil, desarrollada de forma nativa para administrar las finanzas personales y de pequeñas empresas.

Página: https://www.gnucash.org/

Repositorio: https://github.com/codinguser/gnucash-android

# Contexto de ejecución 

## Tiempo disponible para pruebas: 

* 2 horas semanales de 1 persona. 
* 8 horas semanales por máquina

## Recursos del proyecto: 

* Máquina local windows y Mac
* Código fuente
* Emulador Android Studio
 
# Objetivos del proceso de pruebas.

GNUCash debe ser capáz de aguantar una prueba random utilizando la técnica de "Monkey". Un monkey que se ejecuta desde el adb que provee Android Studio. Probar el máximo de eventos que soporta la aplicación.

# Funcionalidades a probar 

Realizar pruebas aleatoriamente con el siguiente comando:

~~~
$ adb shell monkey -p org.gnucash.android -v 10000
~~~

También se utilizó DroidBot para hacer pruebas siguiendo una heurística definida

(DroidBot)[https://github.com/honeynet/droidbot]

# Tipos y niveles de pruebas

| Nivel de prueba  | Tipo de prueba  |
|---|---|
| Pruebas de sistema   | Monkey testing  |