# Diagrama de contexto

En el siguiente diagrama de contexto podemos ver cómo se divide la solución de manera contextual. Por un lado tenemos un cliente que se conecta a un Jenkins local o remoto. Este jenkins tiene dos tipos de dashboard, uno para la parte web (Blue Ocean) y otro para la parte móvil (Dashboard de Jenkins). Estos a su vez se conectan a dos tipos diferentes de proyectos: Pipeline y Multiconfiguration. En últimas, lo que hacen estos es servir de orquestadores para correr pruebas en diferentes _forks_ de las aplicaciones.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Contexto%20final.jpeg)