Ghost es un CMS escrito en Node JS orientado en la simplicidad, performance y utilizando las herramientas que los desarrolladores prefieren.

* [Arquitectura](#arquitectura)
* [Modelo de datos](#modelo-de-datos)
    * [Posts](#posts)
        * [Dynamic cards](#dynamic-cards)
        * [Almacenamiento de documentos](#almacenamiento-de-documentos)
    * [Páginas](#páginas)
    * [Tags](#tags)
    * [Usuarios](#usuarios)
        * [Archivos de autores](#archivos-de-autores)
        * [Seguridad de usuarios](#seguridad-de-usuarios)
* [Seguridad](#seguridad)
* [Configuración](#configuración)

# Arquitectura

Ghost es una aplicación web orientada a servicios. En el CORE se encuentra su JSON API, el cual consume un cliente web admin y un cliente web frontend. El admin está escrito utilizando EmberJS framework.  

Por el otro lado, tenemos como backend la capa de datos detrás de un ORM llamado bookshelf y un storage adapter para poder conectarle cualquier tipo de storage system como por ejemplo AWS S3. 

Ghost se caracteriza por ser headless y por lo tanto es agnostico a su front end. Out of the box, tiene el admin y un cliente web sencillo. Se puede utilizar Handlebars para crear themes y así darle un nuevo look a la implementación por defecto del cliente. Deja de todas maneras la posibilidad de integrarse con otros clientes mediante el consumo de la API o utilizando algúna implementación de JAMStack como NextJS, Gatsby o Netify.

![Architecture](https://ghost.org/images/docs/concepts/ghost-architecture.png)

# Modelo de datos

## Posts

Los posts son el principal tipo de entrada en Ghost, y generalmente representan la mayoría de datos guardados.

Por defecto, Ghost retorna una lista de posts, en orden cronológico (más nueva arriba), en un formato parecido a un blog. Sin embargo, el sistema es capaz de un gran numero de personalización.

Estos posts se crean desde el panel de administrador ./ghost usando el editor por defecto. Ahí se puede definir el contenido del mismo: Título, descripción, slug, metadata, autores, tags, etc. Adicional a esto, el sistema permite hacer inyección de código css para definir estilos adicionales dentro del post (antes del </head>).

![](https://ghost.org/images/docs/concepts/editor.png)

### Dynamic cards

Ghost permite agregar otro tipo de contenido más allá de texto: Audio, video, gráficas, datos, elementos interactivos. Estos contenidos se pueden agregar por medio de objetos llamados _Cards_.

![](https://ghost.org/images/docs/concepts/cards.png)

### Almacenamiento de documentos

Internamente Ghost guarda los posts como [Mobiledoc](https://github.com/bustle/mobiledoc-kit/blob/master/MOBILEDOC.md). Este formato tiene varios beneficios como:

* Agnóstico de plataforma: Es posible de ser renderisado sin un parseador HTML.
* Eficiente para transferir: Comprime bien y limita la duplicación de contenido.
* Extensible en tiempo de ejecución: Guarda contenido, no diseño ni estilos.

![](https://ghost.org/images/docs/concepts/mobiledoc.png)

## Páginas

Las páginas en Ghost son un subconjunto de los Posts que excluye su contenido de todos los feeds. Mientras los posts son usados para contenido agrupado, que es generalmente publicado regularmente (posts de un blog, o episodios de un podcast), las páginas sirven para separar contenido estáticamente con contenido independiente como la página de _contact us_ o _acerca de_.

Dentro de Ghost, cualquier post puede ser convertido en una página chequeando la casilla correspondiente para la misma. Dependiendo del tema de diseño escogido, las páginas aparecen en la barra de navegación.

## Tags

en Ghost, los tags son la taxonomía principal a la hora de filtrar y organizar las relaciones entre los diferentes tipos de contenido.

Probablemente la mejor manera de pensar en tags, en este sistema, es haciendo un símil con los _labels_ de Gmail. Los tags son una forma poderosa de hacer taxonomía dinámica que puede ser usada para categorizar contenido, controlar el diseño, y manejar la automatización de la página.

Existen diferentes tipos de tags listados a continuación:

* **Tag regular:** Todos los tags vienen con su propio objeto de datos y pueden tener un título, una descripción, una imagen, y meta data. Los temas de _Ghost Handlebars_ automáticamente generan un archivo de página for cada tag a los que son asignados los posts. Por ejemplo, todos los posts que tengan tag _Noticias_ van a aparecer en _ejemplo.com/tag/noticias/. Igualmente el _sitemap_ se actualiza automáticamente de acuerdo a estos tags.
* **Tag primario:** Ghost tiene el concepto de *primary_tag*, usado simplemente para referirse al tag más importante de entre la lista de tags.
* **Tag interno:** los tags que tienen de prefijo el caracter #, también conocido como _hashtag_, son tags que no son mostrados a los usuarios. Es decir, no son públicos y sirven para categorizar posts o páginas sin que los usuarios vean explicitamente la categorización.

![](https://ghost.org/images/docs/concepts/tags.png)

## Usuarios

Ghost maneja diferentes tipos de usuarios dentro de su sistema. Así, los usuarios _Staff_ tienen acceso al aread de administración con diferentes niveles de permisos.

El sistema maneja los siguientes 5 niveles de _staff_ dentro del sistema:

* **Contributors:** Pueden acceder al sistema y escribir _Posts_, pero no pueden publicar.
* **Authors:** Pueden crear y publicar nuevos _Posts_ y _Tags_.
* **Editors:** Pueden invitar otros usuarios, y manejar _authors_ y _contributors_.
* **Administrators:** Tienen permisos completos para editar todos los datos y configuración.
* **Owner:** Es un administrador que no puede ser borrado y tiene además acceso a los detalles de cobros (billing).

### Archivos de autores

Al igual que con los _Tags_, el sistema organiza archivos completos de autores para ser consultados independientemente. Esto incluye _Páginas_ y _Posts_ que tienen múltiples contribuyentes. También son agregados automáticamente al _sitemap_ y pueden tener sus propios _RSS feeds_.

### Seguridad de usuarios

Si se corre el módulo de administracion (Ghost admin client) y el front-end en el mismo dominio, hay ciertos vectores de escalamiento de permisos que son inevitables. Ghost considera a los usuarios _Staff_ como _confiables_ (trusted) por defecto. En caso de requerir usuarios que no son confiables, se debe asegurar que el módulo de admin y el front-end corran en dominios diferentes.

# Seguridad

Ghost esta comprometido con brindar una experiencia segura. Por eso el sistema utiliza todas las técnicas modernas y las mejores prácticas en sus procesos. 

Ghost cuenta con las siguientes características de seguridad:

* **Automatic SSL:** El CLI de Ghost configura automáticamente los certificados SSL en toda instalación nueva.
* **Permisos estandarizados:** Ghost-CLI no corre como _root_ y configura todos los permisos para los directorios del servidor de acuerdo a los standares OWASP.
* **Protección contra fuerza bruta:** Login de usuarios estan limitados a ingresar mal la contraseña hasta 5 veces por hora por dirección IP.
* **Validación de datos y serialización: Ghost ejerce serialización y validación de todos los datos que van a la base de datos. Igualmente tiene protección automática de todos los archivos subidos a la plataforma.
* **Tokens codificados:** Todos los tokens de autenticación de usuario están protegidos por codificación base64 con _secreto_ del lado de servidos. Todos los tokens sirven una sola vez y siempre expiran.
* **Password hashing:** Ghost permite autenticación siguiente los standares OWASP con todos los passwords siendo encriptados (hashing and salted) usando _bcrypt_.
* **SQLi prevention:** Ghost utiliza _Bookshelf ORM + Knex query builder_ y no permite generar ninguna inyeccióin de código SQL. Ghost no tiene interpolación de variables directamente en strings SQL.
* **XSS prevention:** Ghost usa strings seguros con caracteres de escape en todo lugar para evitar problemas de interpretación, especialmente en todos los _Handlebars helpers_ usados en los temas de diseño personalizado.
* **Manejo de dependencias:** Todas las dependencias son continuamente escaneadas con _NSP_ para asegurar la integridad de las mismas.
* **Privacidad:** Ghost no guarda información de los usuarios. No es interés de la compañia vender información de sus usuarios o datos a compañias externas. La cantidad de información recolectada por el sistema es personalizable y puede ser activada/desactivada individualmente en cualquier momento.

# Configuración

Para instalaciones locales de Ghost, un archivo de configuración es creado por defecto. Este archivo puede modificar el comportamiento del sistema, y provee un rango variado funciones que pueden sobreescribir ciertos aspectos de la plataforma.

Existen varios parámetros opcionales y tres parámetros requeridos. Estos últimos son _url_ y _database_ que se requiren durante la configuración, y _mail_ que necesita ser configurado una vez Ghost es instalado.

La configuración dentro de Ghost es manejada por _nconf_. Un archivo de configuración debe contener un JSON válido localizado en el root del programa. Cualquier cambio en este archivo requiere que Ghost sea inicializado nuevamente (_ghost restart_).

Ya que Ghost está hecho en Node.js, y este tiene el concepto de _ambientes_, el sistema soporta tener hasta dos ambientes diferentes: *development* y *production*. Todas las publicaciones corren en modo _production_, mientras que el modo _development_ puede ser usar para probar y construir localmente nueva funcionalidad. Los archivos de configuración reflejan el tipo de ambiente que se usa. Así, se tienen dos tipos de archivos de configuración:

* config.development.json
* config.production.json

Para más información sobre el tipo de parámetros configurables, se puede visitar la [página de configuración oficial](https://ghost.org/docs/concepts/config/).