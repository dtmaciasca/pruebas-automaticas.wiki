# Febrero 22, 2020

Reunión de grupo que tuvo lugar de manera presencial con participación total de los integrantes. En ella discutimos las tareas a realizar durante el primer microsprint del [Sprint 2](https://github.com/dtmaciasca/pruebas-automaticas/wiki/Sprint-1). Se selecciono la segunda aplicación movil con la que se va a trabajar **GNU cash**.

Se realizo la instalación de Jenkins en cada uno de los computadores personales de cada integrante, donde se configuraron todos de la misma manera. El grupo se puso de acuerdo de como se van utilizar los pipeline para las pruebas, de como seria su estructura y se definieron los mockups de las primeras pantallas que se van a realizar. 

![](https://www.lucidchart.com/publicSegments/view/98df5c00-268c-4741-b4a5-bb13ee748c85/image.png)

El grupo decidió hacer las pruebas E2E para la aplicación Web de Ghost en Cypress y Puppeteer. Las pruebas que se van a realizar son las siguientes:

* Despliegue de página de preview
* Login
* Búsqueda de posts y páginas
* Creación y visualización de post nuevo
* Modificación y visualización de post previamente creado
* Creación y visualización de página nueva
* Modificación y visualización de página previamente creada
* Creación de tags (Regular, Primario, e interno)
* Modificación y visualización de páginas y posts con nuevos tags

Para la aplicación móvil, se esta trabajando en la compilación y despliegue de Android desde Jenkins.
 
En la reunión surgieron algunas dudas, en las que cada uno de los integrantes se comprometió a investigar para la siguiente reunión:

* Editar o crear vistas en Jenkins
* UI Jenkins
* Como ejecutar scripts cypress y puppeteer en jenkins.
* Headful con docker
* Pruebas e2e en Android

# Marzo 01, 2020

Durante la semana se investigó sobre la implementación headful en Jenkins desplegado en el docker. Se hicieron pruebas con cypress y el plugin xvfb, a pesar de que corrieron usando recursos de Chrome no se logró la visualización que se requería. Se concluyó por tanto que las pruebas headful se correrán en Jenkins de forma local.

Se realizó la investigación sobre como realizar la interfaz de la aplicación en Jenkins, se encontraron plantillas y ejemplos con Jelly, sin embargo no se han puesto a prueba.

Se realizó la investigación de GNU Cash y se documentó la arquitectura, set up y navegabilidad en la wiki.

Se diseñaron las estrategias de prueba e2e y se implementaron en Cypress y Puppeteer para Ghost. En el caso de Wikipedia se intentaron implementar en Jest y Apium. Adicionalmente, se corrieron pruebas random para Ghost en Cypress y, para Wikipedia y GNU cash se utilizó el adb de android para correr monkeys.

# Marzo 03, 2020

Durante la semana se trabajo en las pruebas BDT para cada unas de las aplicaciones, para las móviles se decidió trabajar con Calabash y para la Web con Cucumber. También se trabaja en la generación del pipeline, recibiendo parámetros de entrada para ejecutar las pruebas E2E y las de Random desde Jenkins. 

En la sustentación del día de hoy, se mostró el avance con Jenkins y algunas pruebas que se realizaron en los aplicativos. Se llego a la conclusión de que se debe modificar un poco los objetivos de la estrategia de pruebas de los monkeys y agregar casos de uso a las pruebas BDT que no se estaban teniendo en cuenta.

