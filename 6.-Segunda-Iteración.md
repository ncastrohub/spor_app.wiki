### Resumen de la entrega

Se separo al perfil loggeado en la aplicación de la creación de las aplicaciones.
Se le  dio la posibilidad a los usuarios que crean calificaciones de elegir de que forma se van a resolver las calificaciones creadas.
Ademas se pusieron en integración continua las dos aplicaciones de frontend.
Se refactorizo el codigo del backend, muchos test no estaban correctamente implementados, por ejemplo, consumían la base de datos. Se refactorizaron con datos mockeados.
En la parte del dominio se cambiaron los nombres de algunas clases y metodos para que sean mas claros.

### Diagrama de casos de uso:
![Casos de uso entrega 2](http://www.plantuml.com/plantuml/img/VP5D2W8n38NtFKMMkl0AeeXk5V_sSPhHG6s7D3FWxSqeIaV5LGbzNzvBCikAekqrk42rWYOGFbyKF0jLoYawvtPDaaCcWSaKHWiX5EXG63FiBomRus_pfXaFTVDMAIfNA9a-ljOdPOe4RKHWtwjgqrLc1WqAGeKU_xK-sXlOWli4dlufbu7EBB1ASaLzY1SOFjo6k7Db_PxOia9igKlGzrxN3-rFfLZymiAc4mAVSWawzovU2x5z34dAVLopBRWXjQMSGlUDFIqBR4RHsuNl)

### Casos de uso (Nuevos)
* Elegir formato de calificacion para ThirdPartyApp: se puede elegir entre tres formatos de calificacion predefinidos.
* Ver listado de ThirdPartyApp: Un user de Spor tiene que poder ver todas sus aplicaciones creadas.
* Obtener Identificacion para cada ThirdPartyApp: el usuario de SPOR debe poder accder a la api_key identificatoria de sus app creadas. 
* Crear varias thirdPartyApp: un user de SPOR debe poder crear tantas aplicaciones para calificar como desee.


### Diagrama de clases

![diagrama de clases](http://www.plantuml.com/plantuml/img/bLFBJiCm4BpxAwoSseWUk4O8bIC8YGeAryYDDwbL9xQyJb24-7VMJlgAWWItUFOnixERDNhXV5jhLcY1oBTxvUI6eFx1Mlx5c6rtMXNyiV5GWUDA7f4txrHJSQY5qXDCM9KVe9-WZQXX0ad0mYdhbMac4LMSeISq3IzQzAREdV2Gbmgqn9Cs8MK-XcDaCVQ8ZppGBZEEe4jcdUge0IySX3u8zE63r4KgN8KtF4qFdyBXyjYweh1KXSzBHzqlIN11JKE8iMyschTnfbGQoBQn_5cXlxkoz9xCiJWPjaLmC-xib9aWblXQ1up5R6o7Ak8V1Nm8tOhWvhQtSB6zVsqWscqYXEVPtadZIpaSnTm5i0iPhsGkaHzlfYDLSDBY08tkO74L9IyxSxwjkEMvbOO9RlXiQU0Fn3ofHTCdF5sjU7ARJ2uw6_oVIpnFcCMDv5WO1_9lkNul_510BbnJ6ggvNamMbSTtxWcO5Fn6GXVFZYSMuZ5lq3Kxv1eQIN_s3m00)