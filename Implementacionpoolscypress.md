
### Cypress - A priori
 Para las pruebas e2e en Cypres se generaron varios paquetes de datos a través de la plataforma mockaroo incluyendo data para post, paginas, tags, usuarios e información de la página. Dentro de la estrategia se generaron datos con caracteres especiales (Naughty) y datos con valores muy grandes para analizar el comportamiento de la aplicación Ghost respecto a estos modelos de datos. Estos archivos fueron cargados dentro de la carpeta fixtures y se usaban en las pruebas mediante la función cy.fixtures de cypress. Los archivos generados fueron ghost_general.json, ghost_post_naughty.json, ghost_post.json,ghost_slug.json, ghost_tag.json,ghost_user.json. Para todas las pruebas que requieran autenticación del usuario, se usaron los datos a priori cargados manualmente en el archivo ghost.json.

### Cypress - Dinamico
Para las pruebas e2e en Cypress con data pool dinámico se generaron varios API a través de la plataforma de mockaroo. Estos API se configuraron en la plataforma siguiendo la estrategia de datos correctos, datos malos(naughty) y datos de tamaño grande para las diferentes funcionalidades de Ghost. Estos APIs son llamados al inicio de la ejecución de las pruebas a través de la función  cy.request y usados en las pruebas a conveniencia. 
Los API generados son:

* [ghost_post.json](https://my.api.mockaroo.com/ghost_post.json?key=e41270f0)
* [ghost_tag.json](https://my.api.mockaroo.com/ghost_tag.json?key=e41270f0)
* [ghost_tag_naughty.json](https://my.api.mockaroo.com/ghost_tag_naughty.json?key=e41270f0)
* [page.json](https://my.api.mockaroo.com/page.json?key=e41270f0)
* [slug.json](https://my.api.mockaroo.com/slug.json?key=e41270f0)


### Cypress - Aleatorio
 Para las pruebas e2e en Cypress con data pool aleatorio, se instaló la libreria js-faker **Importante: Ejecutar npm install para poder ejecutar las pruebas**. Mediante la librería faker se generaban los distintos datos a medida que se necesitaban en cada una de las pruebas realizadas. 
