# Ghost

Ghost es un CMS escrito en Node JS orientado en la simplicidad, performance y utilizando las herramientas que los desarrolladores prefieren.

## Arquitectura

Ghost es una aplicación web orientada a servicios. En el CORE se encuentra su JSON API, el cual consume un cliente web admin y un cliente web frontend. El admin está escrito utilizando EmberJS framework.  

Por el otro lado, tenemos como backend la capa de datos detrás de un ORM llamado bookshelf y un storage adapter para poder conectarle cualquier tipo de storage system como por ejemplo AWS S3. 

Ghost se caracteriza por ser headless y por lo tanto es agnostico a su front end. Out of the box, tiene el admin y un cliente web sencillo. Se puede utilizar Handlebars para crear themes y así darle un nuevo look a la implementación por defecto del cliente. Deja de todas maneras la posibilidad de integrarse con otros clientes mediante el consumo de la API o utilizando algúna implementación de JAMStack como NextJS, Gatsby o Netify.

![Architecture](https://ghost.org/images/docs/concepts/ghost-architecture.png)