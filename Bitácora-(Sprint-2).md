# Febrero 22, 2020

Reunión de grupo que tuvo lugar de manera presencial con participación total de los integrantes. En ella discutimos las tareas a realizar durante el primer microsprint del [Sprint 2](https://github.com/dtmaciasca/pruebas-automaticas/wiki/Sprint-1). Se selecciono la segunda aplicación movil con la que se va a trabajar **GNU cash**.

Se realizo la instalación de Jenkins en cada uno de los computadores personales de cada integrante, donde se configuraron todos de la misma manera. El grupo se puso de acuerdo de como se van utilizar los pipeline para las pruebas, de como seria su estructura y se definieron los mockups de las primeras pantallas que se van a realizar. 

![](https://www.lucidchart.com/publicSegments/view/98df5c00-268c-4741-b4a5-bb13ee748c85/image.png)

El grupo decidió hacer las pruebas E2E para la aplicación Web de Ghost en Cypress y Puppeteer. Las pruebas que se van a realizar son las siguientes:

* Depliegue de página de preview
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
