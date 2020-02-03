Wikipedia es una enciclopedia libre de varios idiomas y que se puede editar de manera colaborativa donde han redactado más de 2000 millones de artículos. La enciclopedia tiene una aplicación para iPhone y Android, gracias a esta muchas personas pueden consultar contenidos enciclopédicos, definiciones, ver imágenes y conseguir ayuda para trabajos, tareas o simplemente por ocio.

* [Arquitectura](#arquitectura)
* [Modelo de datos](#modelo-de-datos)
* [Seguridad](#seguridad)

# Arquitectura

Wikipedia se ejecuta sobre el software libre MediaWiki, el que esta desarrollado en PHP. Este se aloja en un cluster, donde los servidores esta situados en los varios lugares del mundo como Florida, Ámsterdam y Corea.
La arquitectura de la aplicación móvil esta desarrollado en Android nativo, lo que permite que los artículos se carguen más rápido, con menos uso de datos y agrega funciones que no están disponibles en la versión web, como por ejemplo guardar paginas para leerlas más tarde y compartir contenido de imágenes en las redes sociales. Maneja una versión estable y una beta, la aplicación trabaja para las versiones 4.4 (Kitkat) y superiores. La aplicación permite sincronizar las lecturas con otros dispositivos o navegadores. 
La aplicación se puede instalar o mover a medios externos, por ejemplo en una tarjeta micro SD.

Arquitectura de Software de Wikipedia (Web). 

![](https://upload.wikimedia.org/wikipedia/commons/thumb/5/51/Wikipedia_webrequest_flow_2015-10.png/798px-Wikipedia_webrequest_flow_2015-10.png)

# Modelo de datos

## Wiki:

Son paginas editadas directamente desde la aplicación donde los usuarios pueden ingresar, modificar y eliminar el contenido que se está compartiendo. La aplicación permite guardar la wiki que se desea leer, para verla más tarde con o sin conexión y poderla sincronizar con otros dispositivos móviles o web. Se caracteriza por tener títulos únicos, los que consisten en que cuando se le agrega corchetes al [[titulo]] este se convierte en un enlace web, que lo llevara a la definición (wiki) de esa palabra.

![Wiki](https://www.lucidchart.com/publicSegments/view/7cc32ec8-0c8e-4cbd-ac3b-f03e7e767f9e/image.png)

El tipo de contenido que permite agregar Wikipedia son las imágenes, archivos en un procesador de texto, esquemas en SVG y pueden agregar imagenes animadas. No se acepta texto plano, archivos en word, open document, pdf y videos. No se puede subir imágenes con el texto y las tablas se tienen que crear desde la Wiki. 

# Seguridad

* **HTTPS**: Todo el trafico de la red de la aplicación se realiza a través de HTTPS, lo que hace que se una conexión encriptada. 
* **Permisos**: Requiere de los permisos del usuario para poder acceder a algunas funcionalidades, como el uso de los datos, acceso a multimedia y el permiso de las notificaciones. 
* **Derechos de autor**: Wikipedia protege los derechos de autor especificando una ficha o resumen del articulo o recurso que se publique. Cuentan con licencias que permiten el uso comercial de los contenidos. Se debe de subir las referencias de los artículos con fuentes fiables.

