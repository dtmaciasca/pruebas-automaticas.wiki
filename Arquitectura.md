# Diagrama de Contexto

En el siguiente diagrama podemos evidenciar que se divide en tres partes: el cliente, el dashboard y el Orchestrator. El cliente, es el usuario que va a interactuar directamente con el dashboard para el uso de las pruebas automatizadas. El Dahsboard es la interfaz donde se pueden ejecutar los test y donde se mostrara el resultado generado por Jenkins. Se está validando si se va a personalizar la interfaz propuesta por Jenkins o si se realiza un desarrollo a la medida consumiendo la api de Jenkins. El Orchestrator va a ejecutar las pruebas automatizadas por una serie de instrucciones que se van a configurar para cada tipo de prueba. Adicionalmente, Jenkins tiene una base de datos incorporada, es donde va almacenar toda la información del sistema. 

![](https://www.lucidchart.com/publicSegments/view/6570fd2f-e041-4c5c-b9dc-4744b3e18b1d/image.png)

# Diagrama de Desarrollo

![](https://www.lucidchart.com/publicSegments/view/20c19243-8d00-403e-9d07-a060e0a8b94e/image.png)

# Diagrama Componente conector

![](https://www.lucidchart.com/publicSegments/view/2a8bc872-b2d9-4442-ab9c-66a1f430e9ec/image.png)

# Diagrama de Despliegue

![](https://www.lucidchart.com/publicSegments/view/2c8a7fd2-0a9d-402c-a106-04a35bc845a8/image.png)

Nuestro Jenkins, así como el dashboard, estarían montados sobre la nube de Amazon (AWS) donde correría en una instancia ec2 al que le adicionamos un EBS. Amazon provee de fábrica una instancia Jenkins con autoescalamiento configurado. Creemos que este autoescalado podría ser útil en caso de hacer pruebas en paralelo, sin afectar el rendimiento de los sistemas probados y, por lo tanto, las pruebas.