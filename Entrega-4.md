### Resumen
Se trabajo cerrando los flujos de AMB de aplicaciones de terceros, campos personalizados y roles. Ademas se hizo un refactor muy importante del cliente web de SPOR. Se mejoro la implementación de las rutas de Angular, se actualizo a Angular7. 
Se comenzó a utilziar angular flexlayout, esto permitio una mejor disposicion de los elementos en la pantalla ya que el grid system de Angular Material(la biblioteca que forma parte del 90% del diseño de la aplicación) no es muy intuitivo.
Se realizo la puesta en marcha de Swagger (mediante flasgger una herramienta que intregra Swagger a Flask). Además se dieron los primeros pasos en la documentación con Sphinx. 
Se creo la funcionalidad del Gráfico de comparación que permite ver Calificaciones Totales vs Calificaciones Resueltas, en el periodo del ultimo mes.
Se elimino la funcionalidad de SignUp de la aplicación, el login engloba estas dos cosas, esto permite mas simplesa para acceder para los usuarios nuevos.

### Casos de uso

![casos uso entrega 4](http://www.plantuml.com/plantuml/img/bPB1IWGn38RlynGvwi5Na5r4RwBWwZtRPcSZdQOagQ1FRsQ5LGOSz9o_N_ylP6EEwdqgGw63WmieZqU7p4h9MUem34zDzDb8uUeQBhR54VRuYZ19vWCdJ962tP7rCKZlszOk5o-wK_K8gj5YzB1tfahGAmBdENK6DbI4X1dNq2y4XSCW2sHQ2zuM7WdkH2VqK_O6o-AlDOEpy_rFPvL2DiEwTLGM-mBDCl-79PpQJ20rgL7k8wJ-1embZ8e14aWdqBTPr7Dnd6k-sNAYP9sYZFswwmtL7AVn2G00)

![casos uso entrega 4](http://www.plantuml.com/plantuml/img/ZP91JWCn34NtEOMNTD4heA8vG2i41mY9fxMKYIF76G6dnsaHwan5rKKMbjzt_dUog-f5svHSmb516OIE9uL8Wa69itFkxKHoCEhhfHJOFiFJ8EYXPSWDPuRtYh8VhRVvXmm-qKZ11ni7c5KG8jUxkls74cQ4HEOlCaI4LfiNuleOBPpmGNJmKp4x1QLoDglVlhkpnhNlkyEAy8IHU2s2ugN7ZxxxkLIsjglWplqLbtrnvh0QqhClH4l9AzQ6QUxGQjK5SpH_Ycl9y4lrkUVqo_0tCO8TGsUVMEpH9nGA36TEyLDvutPsbNsY7m00
)



Casos de uso (Nuevos)

UserOfApp:
* Califica un campo personalizado de calificación: un usuario de una aplicación de terceros tiene que poder calificar un campo personalizado de calificación configurado previamente.

ThirdPartyApp: 
* Obtiene promedio para cada rol: Una aplicación integrada tiene que poder pedir el promedio de calificación paa un usuario y al mismo tiempo este resultado tiene que ser para cada rol configurado en la aplicación. 
* Obtiene listado de campos de calificación personalizados: una aplicación integrada tiene que poder pedir el listado de campos de calificación personalizados configurados en la aplicación. 
* Obtiene listado de roles: una aplicación integrada tiene que poder pedir el listado completo de los roles que hay configurados en la aplicación.


SporUser:
* Ver gráfico con calificaciones totales vs calificaciones resueltas para cada ThirdPartyApp: un usuario de Spor tiene que poder ver un gráfico donde pueda comparar las calificaciones totales y las que fueron resueltas, esto en el periodo de tiempo del ultimo mes.
* Alta baja modificación Campos Personalizados: un usuario de Spor tiene que poder crear, modificar y eliminar campos personalizados de calificación para cada app.
* Alta baja modificación Roles: un usuario de Spor tiene que poder crear, modificar, eliminar los roles de las aplicaciones.
* Alta baja modificación ThirdPartyApp: un usuario de Spor tiene que poder crear, modificar, eliminar las applicaciones de terceros.

### Diagrama de Clases

![Diagrama de Clases](http://www.plantuml.com/plantuml/img/pLTBJzmm4BxdLrXx2h0WSLsf5MtLLXnA4OzU4B9CubqiaZYodKKhn7_lJEmuTjPi5_NGtX9x7j_CV3EJd6d3bEdgAkDDLvDVhEgO4RBv9dXLtcnQ_f9TtroTNtmd7yXC6oMQrIoxkFtn-UiLde3E0rUpx3NBYeffJMuUXIelmUJcKzkIboopEeJNJ5J32si5VUARuRLXDH-UIwuB9Lg4C1o90fw_TDh8EePtTxyWHNzEjLmQkiH3dTrghdukmJtUznSTdEWiEoQ5uinmgZay68IG7pArqdDoUFZqp9G-09argqI9KafM-S62WA4hMN4TNY4alBC8ip5y3n1J1-5V1n5URqVezIwLN8eADLpG23dCouEGmsCh2jCfdigUxgnITcG3Pssh4UTTL9Rx0B1F5iOuU5zOeo3afAuWQ5k1Fl4Zp5vkcpGBJ5N7gO7djolhf08_7isOEakS4N2A2DkuHzX0mVF6y1LNpbjsfBYMrPhdqJbaQIr52RTOO4Uhdb5vKCGvIIgXItH6PZLhDZDoU7nCPgUpIJSi2DOZAJW6lkXBJtKX5I_tapMFp5W59t_gXAtUj7Y-QLo_U9sfVQJ4Wa0RGDBYI2I8nbItjUpVRTLZ1RGhHqYH2s9zw6IF-wYtIKOYbctx2rAGjEppC29t6Sc6TfoOIPPpqiBNNAr5WPryH5vWk1fHlBgvavVGkQIrSXG62GF-EBLGkcjnoEJ2CMrG4EMSx6bXnKqU3jv0wjL7Do0b9oSV_VLM9pgfL3X-chVKJVGv6UO2V-wdBXtSUtiJc7Os9qo1JfJkf1vjsOhdSLaClk7acnEVGP2YTbLvX3W4EbLW2r-obMYOaIhjOoaLnIYc6GtsJAXOyeh3145TNq9HqbqvO6kk429wwlNYFUan1vF19dQC1Xg8ue02DyjAClCd5vHL5UtRRczd1y1uv1zIQ4eFIw8nmFHzND1WIEz3iXXTZuZ26jPT7LJL7aE3h4N95IG3hKyxOwXAF-b5cP0QDiH4ScHKFtZcf1BQ43iqqhueQbeA0IEzFUHvxpZAICmZg_cmeKRKdBAcf2rlIWXosqfVbQHZkQH17VDaGxpPFY4H9dJRetbY0EEEiidmxFjta1ot_nSuY0Cn_3K4JrhfbiOkIEx39MhJdiTRfvFcJNtlxzfzmqfroykjCgHmonIhjMkcyDE4uickFJ1Pb31bdLdRajH8QaLs6R7pUZAgTwsUTuZIfO9WtEoQZB9Tggmiuq_GuLV8HnZboMOG3AR_aXBRAJ8UpvDtEq0E9MaGVLYyBH5duMsvfEypc8dmz_eR)
