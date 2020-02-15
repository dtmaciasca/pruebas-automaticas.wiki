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

# Febrero 8, 2020

El grupo se reunió con el profesor Mario Linares por medio de Zoom en la que se discutió la idea que se tenía de la arquitectura general del proyecto y los avances que se habían logrado hasta el momento. Se realizaron, entre otras, las siguientes preguntas:

* **¿El programa debe tener interfáz gráfica (web, por ejemplo)?** 

Aunque no es completamente necesario, ya que la herramienta puede ser desarrollada para correr sin interfáz gráfica, sí aconsejó que se hiciera interfáz web por el nivel de esfuerzo que implica tener un grupo de cuatro personas.

* **¿La tecnología escogida es de libre elección?** 

Sí. El grupo es libre de escoger la tecnología que considere apropiada.

* **¿Qué tan genérico/específico debe ser la herramienta creada?**

La herramienta no se va a hacer genérica. Todas las pruebas están enfocadas a las tres herramientas escogidas para probar.

* **Tenemos el código fuente de Ghost, y éste tiene pruebas unitarias. ¿Las podemos utilizar?**

Entre los objetivos del proyecto del curso no está el de hacer pruebas unitarias. Sin embargo, si logramos integrar estas pruebas al proyecto el profesor nos recompensará con un bono sobre la nota final.

* **¿La herramienta debe ser montada en la nube?**

El grupo es libre para elegir sobre qué infraestructura va a correr la herramienta.

* **¿Cómo accederiamos a las aplicaciónes?**

Se puede definir el acceso a la aplicación de diferentes maneras. Para la web, se puede correr localmente y ejecutar las pruebas sobre la misma o se puede desplegar en algún servidor y usar la URL para probar.

En cuanto a las aplicaciónes móviles, estas pueden ser probadas por medio de emuladores corriendo las respectivas APK, o se pueden ejecutar con un dispositivo nativo conectado por cable a la máquina donde está alojada la herramienta.

* **¿Vamos a tener varias versiones de las aplicaciones?**

Sí. Las pruebas de regresión ha de hacerse con diferentes pruebas de las aplicaciónes. Por ejemplo, la versión beta de wikipedia contra la versión estable de la misma.

* **¿Qué tan conveniente es correr las pruebas de forma paralela?**

No hay restricción de correr las pruebas en paralelo o no. Sin embargo, se aconseja correrlas de manera secuencial ya que esto podría afectar el rendimiento (y por lo tanto los resultados) de las mismas.

* **¿Qué recomendaciones nos dá para desarrollar la herramienta?**

El profesor recomienda usar colas de mensajes para la repartición de las tareas. Estas colas pueden ser generales para la herramienta o específicas por cada uno de los tipos de prueba.

Además, nos recomendó tener en cuenta que vamos a tener un conjunto de dispositivos por probar, por lo que pensaramos en una matriz de pruebas.

# Febrero 9, 2020

El grupo se reunió por Zoom para definir los detalles de la propuesta final y para repartirnos tareas. De esta manera, logramos crear los diferentes diagramas y puntos de vista entre todos. Estos diagramas son:

* Diagrama de Contexto
* Diagrama de Desarrollo
* Diagrama Componente Contector
* Diagrama de Despliegue

Por último se asignaron responsabilidades, y se comentaron los avances hechos en la estrategia de pruebas tanto para Wikipedia como para Ghost.

# Febrero 15, 2020

El grupo entero se reunió con el profesor presencialmente. La idea de la reunión fue la de sustentar el avance del proyecto mostrando las siguientes cosas:

* Arquitectura y solució propuesta
* Pruebas exploratorias
* Documentación de instalación
* Estrategia de pruebas

Igualmente se realizaron varias preguntas a las que el profesor respondió. Entre ellas se encuentran:

**¿Tiene sentido tener una prueba headful que no muestre el explorador ejecutando las pruebas?**
No, el headful debe ser visto porque es la manera más sencilla de ver que la prueba se está ejecutando.

**¿Es posible correr pruebas en emuladores sobre una máquina virtual?**
No, según experiencia del profesor es difíficl correr un emulador sobre una máquina virtual. Se recomienda correr emuladores sobre máquinas físicas por limitaciones técnicas.
