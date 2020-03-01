GNUCash es una aplicación financiera personal y de pequeñas empresas de código abierto.  Permite administrar montos de bienes y gastos y saldos de apertura de capital de inversión.

## Arquitectura
En el siguiente diagrama se observa el arreglo de los principales componentes de GNUCash.

![](https://www.gnucash.org/images/diagrams/components.png)

GNUCash cuenta con una capa de fragments y activities que constituyen la UI. Tiene una segunda capa compuesta por el modelo y como se observa en el diagrama de componentes anterior maneja una base de datos local SQLite.

![](https://www.lucidchart.com/publicSegments/view/bcb0d9a1-9814-4990-b5a3-8ccac8b7db7a/image.png)