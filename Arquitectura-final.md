# Diagrama de contexto

En el siguiente diagrama de contexto podemos ver cómo se divide la solución de manera contextual. Por un lado tenemos un cliente que se conecta a un Jenkins local o remoto. Este jenkins tiene dos tipos de dashboard, uno para la parte web (Blue Ocean) y otro para la parte móvil (Dashboard de Jenkins). Estos a su vez se conectan a dos tipos diferentes de proyectos: Pipeline y Multiconfiguration. En últimas, lo que hacen estos es servir de orquestadores para correr pruebas en diferentes _forks_ de las aplicaciones.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Contexto%20final.jpeg)

# Diagrama de desarrollo

Para el diagrama de desarrollo, se tienen dos dashboards que son la primera capa con la que el usuario interactúa. Esta capa se comunica con el orquestador (Proyectos pipeline y multiconfiguration), y con un generador de datos el cual es una capa con la que se va a dar el insumo para trabajar los datos de las diferentes pruebas. Estos orquestadores se comunican a los diferentes programas por medio de proveedores de pruebas para finalmente generar resultados que son mostrados por medio de los diferentes dashboard configurados.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Diagrama%20de%20desarrollo.jpeg)