# Diagrama de Contexto

En el siguiente diagrama podemos evidenciar que se divide en tres partes: el cliente, el dashboard y el Orchestrator. El cliente, es el usuario que va a interactuar directamente con el dashboard para el uso de las pruebas automatizadas. El Dahsboard es la interfaz donde se pueden ejecutar los test y donde se mostrara el resultado generado por Jenkins. Se está validando si se va a personalizar la interfaz propuesta por Jenkins o si se realiza un desarrollo a la medida consumiendo la api de Jenkins. El Orchestrator va a ejecutar las pruebas automatizadas por una serie de instrucciones que se van a configurar para cada tipo de prueba. Adicionalmente, Jenkins tiene una base de datos incorporada, es donde va almacenar toda la información del sistema. 

![](https://www.lucidchart.com/publicSegments/view/6570fd2f-e041-4c5c-b9dc-4744b3e18b1d/image.png)

# Diagrama de Desarrollo

Para el diagrama de desarrollo, se tiene un Dashboard el cual es la primera capa con la que el usuario va a interactuar. Esta capa se comunica con el Orchestrator, que como ya se mencionó anteriormente será implementado en Jenkins, y con un generador de data el cual es una capa con el que se va a dar el insumo para trabajar las pruebas (datos). Se va a utilizar Pipelines en donde se integraran los proveedores de tests y se automatizaran las pruebas. Los Pipelines serán imágenes de docker con la información necesaria para la generación de scripts de las pruebas. Finalmente, se compilaran los resultados para procesar la imagen de cómo se quieren mostrar los reportes en el Dashboard.

![](https://www.lucidchart.com/publicSegments/view/5965351f-32b6-462b-ae9f-f9bccc368ac9/image.png)

# Diagrama Componente conector

El punto de entrada al sistema sería el dashboard desarrollado/configurado como plugin en nuestra instancia de Jenkins. Está tendría una conexión con el core de Jenkins que serviría como un orquestador que configuraríamos con diferentes _pipelines_ que llamarían a los tres servicios disponibles: E2E testing (headless y headful), Random tests, y Behavior Driven Tests. Estos servicios llamarían finalmente a los proveedores que son, en última instancia, los que corren las pruebas. Un ejemplo de esto sería Protractor como proveedor de E2E tests. A su vez, este estaría conectado a un _Data Generator_ que a su vez tendría su propio proveedor.

![](https://www.lucidchart.com/publicSegments/view/2a8bc872-b2d9-4442-ab9c-66a1f430e9ec/image.png)

# Diagrama de Despliegue

Nuestro Jenkins, así como el dashboard, estarían montados sobre la nube de Amazon (AWS) donde correría en una instancia ec2 al que le adicionamos un EBS. Amazon provee de fábrica una instancia Jenkins con autoescalamiento configurado. Creemos que este autoescalado podría ser útil en caso de hacer pruebas en paralelo, sin afectar el rendimiento de los sistemas probados y, por lo tanto, las pruebas.

![](https://www.lucidchart.com/publicSegments/view/2c8a7fd2-0a9d-402c-a106-04a35bc845a8/image.png)

# Diagrama de Información

Utilizar Jenkins como orquestador de pruebas automáticas tiene muchos beneficios, pero el que nos interesa para el caso de uso son sus pipelines. Con ellos podemos correr pruebas de casi cualquier tipo siguiendo 3 stages: Checkout del código fuente, compilar o correr el programa y correr sus pruebas. A continuación se va a explicar cómo se va a llevar a cabo.

Se van a configurar una serie de Jobs/Projects que no son más sino tareas ejecutables que van a correr nuestros pipelines. Un ejemplo serían las pruebas e2e headless utilizando protractor contra nuestra aplicación Ghost. De esta manera, se van a tener varios Jobs que encapsulan cada uno de los tipos de pruebas a ejecutar. Estos Jobs se van a organizar en vistas por aplicación a probar. Por ejemplo, se va a configurar una vista de Ghost donde se encontrarán todos los tipos de prueba a ejecutar, otra vista de Wikipedia Android y otra para la otra aplicación a probar. Estos Builds van a ser corridos a mano, utilizando la UI de Jenkins. Al final de su ejecución, se puede configurar post-build steps si es necesario y/o artefactos con los resultados de las pruebas.

En la gráfica a continuación se ve más claramente el flujo de los pipelines a configurar y lo que se pretender tener al final de éste. 

![](https://i.ibb.co/0srTvsv/Pruebas-Automaticas-Page-2-1.png)
