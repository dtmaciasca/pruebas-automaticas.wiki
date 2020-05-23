# Diagramas
## Diagrama de contexto

En el siguiente diagrama de contexto podemos ver cómo se divide la solución de manera contextual. Por un lado tenemos un cliente que se conecta a un Jenkins local o remoto. Este jenkins tiene dos tipos de dashboard, uno para la parte web (Blue Ocean) y otro para la parte móvil (Dashboard de Jenkins). Estos a su vez se conectan a dos tipos diferentes de proyectos: Pipeline y Multiconfiguration. En últimas, lo que hacen estos es servir de orquestadores para correr pruebas en diferentes _forks_ de las aplicaciones.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Contexto%20final.jpeg)

## Diagrama de desarrollo

Para el diagrama de desarrollo, se tienen dos dashboards que son la primera capa con la que el usuario interactúa. Esta capa se comunica con el orquestador (Proyectos pipeline y multiconfiguration), y con un generador de datos el cual es una capa con la que se va a dar el insumo para trabajar los datos de las diferentes pruebas. Estos orquestadores se comunican a los diferentes programas por medio de proveedores de pruebas para finalmente generar resultados que son mostrados por medio de los diferentes dashboard configurados.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Diagrama%20de%20desarrollo.jpeg)

## Diagrama componente conector

Tenemos dos puntos de entrada al sistema: El dashboard de Jenkins, para las pruebas móviles, y el dashboard Blue Ocean para la parte web. El dashboard de jenkins se conecta a un proyecto multiconfiguration por medio de dos plugins de Jenkins (Android emulator y matrix configuration). Estos se conectan a las diferentes tipos de pruebas, que ofrecen diferentes tipos de proveedor. Así, por ejemplo, Las pruebas E2E web las provee Cypress y Puppeteer. Al final, estas pruebas arrojan resultados que son compilados al final.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Componente%20conector.jpeg)

## Diagrama de despliegue

Jenkins es deplegado en una máquina local junto con su base de datos. A su vez, Jenkins crea diferentes workspaces para los diferentes programas bajo prueba. Así, se crea un workspace local de Ghost, que incluye las pruebas y el programa, mientras que se crean diferentes workspaces para las diferentes configuraciones escogidas en la matriz de dispositivos de las aplicaciónes móviles. Por ejemplo, tendríamos un workspace para las pruebas en android 8.0 y otro para las pruebas en Android 9.0. Por último, tenemos un repositorio con los diferentes _forks_ de los programas a donde los desarrolladores suben las pruebas realizadas y los cambios en los scripts/pipelines.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Despliegue%20final.jpeg)

## Diagramas de información

### Pipeline

El pipeline se maneja para la solución web. Esta gobernado por un archivo (Jenkinsfile) y describe todos los _stages_ que deben ejecutarse dada la configuración de parámetros de entrada. El primer _stage_ es el de la conexión con el repositorio, bajando la última versión de la rama específicada. Luego de esto, el sistema hace un build del programa en un lienzo limpio (borra base de datos, y compila/construye el programa web Ghost). Por último, se ejecutan uno o varios _stages_ de pruebas dependiendo de los parámetros. Todos los _stages_ son reportados y guardados en Jenkins así como los resultados de las pruebas.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Informacion%20pipeline.jpeg)

### Multiconfiguration

Para los programas móviles, el proyecto está gobernado por un archivo Bash (Jenkins.sh) que recibe parámetros directamente del dashboard de multiconfiguración de Jenkins. Muy parecido al de pipeline, este flujo empieza con un _step_ de bajar las fuentes y las pruebas del repositorio base en la rama específicada. Luego pasa a crear o a ejecutar la configuracíon específicada en la matriz de dispositivos abriendo un emulador usando AVD. Luego compila el programa de la fuente e instala la aplicación en el correspondiente emulador. Por último, se ejecutan las pruebas dependiendo de los parámetros de entrada y se compilan los resultados.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Informacion%20multiconfiguration.jpeg)

# Parámetros de entrada

## Web

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Parametros%20entrada%20Web.png)

## Wikipedia

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Parametros%20entrada%20movil%201.jpeg)

## GNUCash

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Parametros%20entrada%20movil%202.jpeg)

# Matriz de dispositivos

## Web

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Matriz%20de%20dispositivos%20web.png)

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Configuraci%C3%B3n%20matriz%20web.png)

## Móvil

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Matriz%20de%20dispositivos%20movil.png)

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Arquitectura%20final/Configuracion%20matriz%20movil.png)