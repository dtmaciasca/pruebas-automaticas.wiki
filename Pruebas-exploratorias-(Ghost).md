Se probó la aplicación de administración de Ghost desde Chrome en un Mac (Mac OS X Catalina). El programa está diseñado para ser accedido via web. Se realizó un video donde se muestra la ejecución de los diferentes módulos del programa para explorar sus diferentes funcionalidades
 
Video: https://www.youtube.com/watch?v=eIVdPxxPuoY&feature=youtu.be

También se probó el cliente del usuario usando Chrome en un MacOS Catalina. A continuación está el link al video donde se ejecutan unas pruebas exploratorias en busca de links rotos y defectos que puedan surgir.

Video Usuario: https://youtu.be/Rg1cxA_7IXA

# Interacción con la aplicación
En esta sección observaremos la navegabilidad de la aplicación y las funciones a las que un usuario accede. Primero se presentará un mapeo de esta y luego pantallazos específicos de la aplicación.

## Navegabilidad

* [Login](#login)
* [Panel de administración](#panel-de-administración)
* [Sección Manage](#sección-manage)
    * [Posts](#posts)
    * [Páginas](#páginas)
    * [Tags](#tags)
    * [Staff](#staff)
* [Sección Settings](#sección-settings)
    * [Configuración general](#configuración-general)
    * [Configuración general](#configuración-general)
    * [Diseño](#diseño)
    * [Inyección de código](#inyección-de-código)
    * [Integraciones](#integraciones)
    * [Labs](#labs)
    * [Configuración personal](#configuración-personal)

![](https://www.lucidchart.com/publicSegments/view/3c71d9f1-900f-45eb-9247-a304587cfb37/image.png)

### Login
Al dirigirnos por primera vez al panel de administración o al tener la sesión expirada(./ghost).
<img src="https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Login.png" width="500">

## Panel de administración
El panel de administración se divide en tres partes: 

1. Búsqueda y vista previa
1. Manage
1. Configuración.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Panel%20admin.png)

## Sección Manage
Esta sección hace el manejo de todos los tipos de objetos que maneja el programa.

### Posts

Los posts permiten crear artículos que se van apilando en las diferentes páginas por orden cronológico.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Posts.png)

**Editar post**

Al dar click en uno de los posts, se puede editar el contenido y los metadatos del mismo.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Edit%20Post.png)

**Post status**

Al dar click en status se despliega el siguiente menú.

<img src="https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Post%20status.png" width="500">

**Post Nuevo**

Desde la página principal de posts, también se pueden crear nuevos posts en el botón de "New Post".

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/New%20Post.png)

### Páginas

Las páginas permiten crear nuevos vínculos que pueden luego ser enlazados al menú de navegación.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Pages.png)

**Editar página**

Al dar click en una de las páginas, se puede editar el contenido y los metadatos de la misma.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Edit%20page.png)

**Página nueva**

Desde la entrada principal de páginas, también se pueden crear nuevas páginas en el botón de "New Page".

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/New%20Page.png)

### Tags

Los tags permiten filtrar posts y páginas con textos de metadata. Estos tags pueden ser privados, o públicos.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Tags.png)

**Editar página**

Al dar click en uno de los tags, se puede editar el contenido y los metadatos del mismo.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Edit%20tag.png)

**Tag nuevo**

Desde la entrada principal de tags, también se pueden crear nuevos tags en el botón de "New Tag".

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/New%20tag.png)

### Staff

Staff es la manera en que ghost llama a los usuarios.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Staff.png)

**Editar usuario**

Al dar click en uno de los usuarios, se puede editar la información del mismo.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Edit%20user.png)

**Invitar personas**

Se pueden agregar usuarios por medio del botón de "invite people". Se usa el correo como identificador único.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Invite%20people.png)

## Sección Settings

En la sección de configuración podemos cambiar parámetros de la página tales como el título, la descripción, la zona horaria, los links del menú principal, la inyección de código, las integraciones, entre otros.

### Configuración general

En esta sección se pueden cambiar algunos parámetros de la página: Título, zona horaria, íconos, entre otros.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/configuracion%20general.png)

### Diseño

En esta sección podemos modificar las páginas que aparecen en el menú principal de la página y crear los enlaces correspondientes. También se pueden cambiar los temas de la página.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Design.png)

### Inyección de código

En esta sección se puede agregar código css adicional para darle estilo personalizado a las páginas y a los posts.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Code%20injection.png)

### Integraciones

Todos aquellos elementos extras (que no son texto) son configurados aquí: Videos de youtube o tweets, por ejemplo.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Integrations.png)

### Labs

Esta sección permite probar funcionalidad que está todavía en beta.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/Labs.png)

### Configuración personal

Al darle click al usuario, en la parte de abajo del panel de administración se puede acceder a links y páginas de configuración propios del usuario activo.

<img src="https://github.com/se-mende/PruebasAutomaticas/blob/master/Pruebas%20exploratorias/personal.png" width="300">