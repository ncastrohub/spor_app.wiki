* Una aplicación que va a proveer una relación comercial entre 2 usuarios, necesita generar un sistema de confianza entre usuarios. Para esto necesita que los usuarios califiquen a otros por sus actividades entre sí. Spor permite dar de alta una aplicación como cliente. Esta va a tener un Api-Key que le va a permitir hacer uso de todas las funcionalidades. 

* Una aplicación cliente va a poder crear un nuevo usuario en Spor el cual también va a estar identificado por un User-Key, puede crear tantos usuarios como quiera.
Este usuarios puede ser calificado por otros usuarios(cuando la aplicación cliente lo necesite). La forma de calificar entre usuarios será configurada desde un backoffice de Spor para ese cliente específico.

* Por otro lado, los usuarios podrán ver su calificación en cada aplicación donde estan registrados. Para que un usuario pueda ligar su estado de calificación con su cuenta, desde la aplicación cliente se le va a proveer a cada usuarios un identificador único, que le permite linkear al user de spor con el user de la cuenta clienta.

* Por último, un usuario podría querer ver la calificación de otro, antes de acceder a realizar una operación comercial. Para esto, los usuarios de la aplicación cliente van a tener a la vista de todos un identificador público para que al ingresarlo en Spor podamos ver su calificación en las aplicaciones que tiene registrada.
