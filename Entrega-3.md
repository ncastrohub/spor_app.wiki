### Resumen de la entrega
Se trabajo sobre la funcionalidad de agregar campos personalizados por parte de un usuario de SPOR a una nueva aplicación creada. Ademas se le dio la posiblidad de crear roles, gracias a esto cambio la manera de realizar calificaciones entre usuarios, ahora es mas versatil y se pueden calificar hasta 5 interacciones diferentes por aplicación.
Se trabajo tambien en los metodos de la api para permitir a las aplicaciones obtener los distintos roles, tipos de valores de calificación, campos personalizados y calificaciones para los usuarios.
Además se encontraron algunos problemas con la tecnología, para realizar los test. El ORM se comporta distinto para la base de datos de test, que usa un motor en memoria y la base de datos aplicativa, que usa POSTGRES.

### Casos de uso

![casos uso entrega 3](http://www.plantuml.com/plantuml/img/XPB1JiCm38RlUGeVuS0he4qLN3V1u6uITukKnfMJLDgU7cVLe2sekyNA__d_utYJCaekNJ21sWoPGVpnbC5v8PizHsFCUy_oaKZWwHaU6Y4K650y9ZYSlEoLFs_x_d6ksvPCCNkBacXnjVlAdY91YGZULLMhEgjcqACWM7IurlgJ87ZDxHWShGbVWZyIlB9qcA_Q1iF2QuMkBmNXGEaMQuHbB6lwUtI3NSy9zYI9e-8NpPng4FidoDtknaphNuyI8HOQ6Ahrhhrg_rVEJ7NiGb3Zh76thvhCkwIYdy-f9lf1HnEER1Tlgq2SMioHDqg5mZ3kmdme59rQPrsUZHvrGxy1)

Casos de uso (Nuevos)

ThirdPartyApp: 
* Obtiene listado de usuarios: Una aplicación integrada tiene que poder pedir el listado de los usuarios que tiene creados.

SporUser:
* Crear campos personalizados para calificar una ThirdPartyApp: al momento de configurar la aplicación el usuario de Spor tiene que poder agregar campos de calificación personalizados además de la puntuación principal de una calificación. Estos campos tienen que poder ser de tipo numerico o de tipo texto.
* Crear roles para calificar una ThirdPartyApp: se tiene que poder configurar en una ThirdPartyApp los roles que van a ser calificados por los usuarios.