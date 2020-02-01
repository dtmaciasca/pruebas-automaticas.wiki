# Enero 28, 2020

Reunión de grupo que tuvo lugar de manera virtual con participación total de los integrante. En ella discutimos las tareas a realizar durante el primer microsprint del [Sprint 1](https://github.com/dtmaciasca/pruebas-automaticas/wiki/Sprint-1), y discutimos, de la lista de aplicaciones recomendadas, cuáles serían las aplicaciones que utilizariamos para el resto del semestre.

El grupo estuvo de acuerdo en usar Ghost como aplicación web, sin embargo teniamos dudas con respecto a las aplicaciones móviles a usar. Se decidió entonces probar dos aplicaciones para explorar la viabilidad de éstas, y comentar los resultados durante la semana. Ambas aplicaciones serían probadas en su versión Android.

Las aplicaciones analizadas fueron las siguientes:

### Web
* Ghost: [https://github.com/TryGhost/Ghost](https://github.com/TryGhost/Ghost)

### Móvil

* Wikipedia: [https://github.com/Wikimedia/apps-Android-Wikipedia](https://github.com/Wikimedia/apps-Android-Wikipedia)
* Habitica: [https://github.com/HabitRPG/habitica-android](https://github.com/HabitRPG/habitica-android)

***

# Enero 31, 2020

Durante la semana el grupo iba comentando sus hallazgos en las aplicaciones analizadas.

El grupo se reunió para dividir tareas y comentar los resultados de la investigación. Las conclusiones fueron las siguientes:

## (Web) Ghost
<img src="https://www.pngkey.com/png/detail/321-3216011_ghost-ghost-cms-logo.png" width="200">

**_Página:_** [https://ghost.org/](https://ghost.org/)

**_Descripción:_** Ghost es el CMS de software libre más popular en la actualidad con más de dos millones de instalaciones desde 2013. Está desarrollado en Node.js y tiene una versión headless que simplifica y vuelve más eficiente la ejecución de todo tipo de pruebas. Además es altamente personalizable ya que cuenta con integración con herramientas populares tales como Slack, Spotify, Youtube, entre muchas otras.

**_Repositorio:_** https://github.com/TryGhost/Ghost

**_Tecnología:_** Node.js.

**_Inconvenientes:_** Ninguno. La instalación y uso fueron sencillas. Se siguieron las [instrucciones](https://github.com/TryGhost/Ghost) provistas por la compañia. Más detalles [aquí](https://github.com/dtmaciasca/pruebas-automaticas/wiki/Setup-aplicaciones-y-ambiente).

## (Android) Wikipedia
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/1e/Wikipedia-logo-v2-es.svg/1200px-Wikipedia-logo-v2-es.svg.png" width="200">

**_Página:_** [https://www.wikipedia.org/](https://www.wikipedia.org/)

**_Descripción:_** Wikipedia es una enciclopedia de contenido libre. En la actualidad cuenta con más de un millón y medio de artículos y es escrita por usuarios voluntarios. Cualquier usuario puede crear, editar, corregir, o ampliar cualquier artículo dentro del programa.

**_Repositorio:_** [https://github.com/Wikimedia/apps-Android-Wikipedia](https://github.com/Wikimedia/apps-Android-Wikipedia)

**_Tecnología:_** Aplicación nativa de Android. Utiliza Java y WebViews.

**_Inconvenientes:_** Ninguno. La instalación y uso fueron sencillas. Se siguieron las [instrucciones](https://www.mediawiki.org/wiki/Wikimedia_Apps/Team/Android/App_hacking) provistas por la compañia. Más detalles [aquí](https://github.com/dtmaciasca/pruebas-automaticas/wiki/Setup-aplicaciones-y-ambiente).

## (Android) Habitica
<img src="https://cdn.worldvectorlogo.com/logos/habitica.svg" width="200">

**_Página:_** [https://habitica.com](https://habitica.com)

**_Descripción:_** Habitica es una aplicacíon _open source_ que permite tratar la vida de los usuarios como si fuera un juego de rol (Role Playing Game) para crear buenos hábitos. Los usuarios suben de nivel al cumplir objetivos, perder vida si no se cumplen, y ganar dinero virtual para comprar armas y armadura para el personaje virtual.

**_Repositorio:_** [https://github.com/HabitRPG/habitica-android](https://github.com/HabitRPG/habitica-android)

**_Tecnología:_** Aplicación nativa de Android. Utiliza Java.

**_Inconvenientes:_** El grupo tuvo problemas instalando y usando la aplicación ya que no es compatible con la última versión estable de Android Studio. Además de esto, fue necesario quitar manualmente la integración con Apple (Apple login) ya que la aplicación no corría con este servicio.

## Conclusiones

El equipo decidió entonces usar Ghost (Web) y Wikipedia (Móvil) principalmente por los problemas de instalación que se tuvieron con Habitica.
