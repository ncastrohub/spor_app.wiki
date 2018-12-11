### Resumen de la entrega

Se trabajo sobre conectar el frontend con el backend mediante la funcionalidad básica de autenticarse en la aplicación y generar al momento de autenticarse una api-key única. Ademas, que se pueda crear y resolver calificaciones pendientes desde una api de terceros con el api-key creada.
Además se creo una aplicacion estatica de test, para poder utilizar en la demo.
En el aspecto de infraestructura se dockerizaron tanto la aplicacion backend como las dos aplicaciones de front.
Se integro con Travis el backend y se puso en funcionamiento el deploy continuo. 

### Diagrama de casos de uso:
![Casos de Uso entrega 1](http://www.plantuml.com/plantuml/img/TT0z3i8m30NWFQVmI0QkW5enCO4G7C0aRcl999NZ8d5x0WA9lmvU_BxdmKqnL9lEueGw0ykWt0y6aPM2SKxE7GRMNKNNTXnXkOB59lLA1HKG1A4TXGE6IlqVkrQgy5X8xr5yPPN-xDxyb1022dVFon3gPDFykEHdkjkJKIBzQ5APqtigMIvVtBk6Kgplk040)

### Casos de uso
* Ingresar a la Aplicación: un usuario tiene que poder ingresar a la aplicación. Con este metodo recibe una api-key única.

* Crear un nuevo usuario calificador: Un cliente tiene que poder crear un nuevo usuario calificador o calificable.


* Crear calificacion con otro user: un usuario de la ThirdPartyApp puede iniciar una calificacion con otro usuario.
* Obtener calificaciones: un usuario de la ThirdPartyApp puede resolver una calificacion pendiente.
* Resolver calificaciones entre dos usuarios: un cliente tiene que poder darle un valor a una calificacion pendiente entre dos usuarios.

### Diagrama de Clases

![diagrama de clases](http://www.plantuml.com/plantuml/img/ZPF1YeCm48RlynJ1axMsiDSUbkvbeTSjUvOGXnAgKIRHfPI--uvPOsD5M45mz9zl_fcCH-iakQwkG5NIMl7HjfLMqkd6Y3l0oJYy80bTmjcHDXU1jTHL26IhYolUGcXaZG0xeGYbmy8YFxX1a6QIBZONMNRzaMGt00_WQr7oZDHhXLnvA-xip6dr66cZIh4gBRLoN7jAArf9ihQRGynQ8hujqcT3h4aZsW3AnTX1nvB2jyYmftx9-k9xbU81XMgCxMgabzSjDRqkaRZ008dHXBQf-Zzsc3nnS2fp4U9ULXs6tCSqnATN7jxig9wQ8IKwKq-2AD4t7rmlFWJV0DlHP_hggMzuJtp1U8sIjqHakvr8QcbkIUpqC4pDmk3BgrP4Sr__Kazc9tNa83PtYFTevZliudx_Fbkh5KcqB2iAVs97D2N_RRy0)