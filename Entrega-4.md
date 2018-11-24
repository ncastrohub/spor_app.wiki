### Casos de uso

![casos uso entrega 4](http://www.plantuml.com/plantuml/img/bPB1IWGn38RlynGvwi5Na5r4RwBWwZtRPcSZdQOagQ1FRsQ5LGOSz9o_N_ylP6EEwdqgGw63WmieZqU7p4h9MUem34zDzDb8uUeQBhR54VRuYZ19vWCdJ962tP7rCKZlszOk5o-wK_K8gj5YzB1tfahGAmBdENK6DbI4X1dNq2y4XSCW2sHQ2zuM7WdkH2VqK_O6o-AlDOEpy_rFPvL2DiEwTLGM-mBDCl-79PpQJ20rgL7k8wJ-1embZ8e14aWdqBTPr7Dnd6k-sNAYP9sYZFswwmtL7AVn2G00)

Casos de uso (Nuevos)
UserOfApp:
* Califica un campos personalizado de calificación: un usuario de una aplicación de terceros tiene que poder calificar un campo personalizado de calificación configurado previamente.

ThirdPartyApp: 
* Obtiene promedio para cada rol: Una aplicación integrada tiene que poder pedir el promedio de calificación paa un usuario y al mismo tiempo este resultado tiene que ser para cada rol configurado en la aplicación. 
* Obtiene listado de campos de calificación personalizados: una aplicación integrada tiene que poder pedir el listado de campos de calificación personalizados configurados en la aplicación. 
* Obtiene listado de roles: una aplicación integrada tiene que poder pedir el listado completo de los roles que hay configurados en la aplicación.


SporUser:
* Ver gráfico con calificaciones totales vs calificaciones resueltas para cada ThirdPartyApp: un usuario de Spor tiene que poder ver un gráfico donde pueda comparar las calificaciones totales y las que fueron resueltas, esto en el periodo de tiempo del ultimo mes.
* Alta baja modificación Campos Personalizados: un usuario de Spor tiene que poder crear, modificar y eliminar campos personalizados de calificación para cada app.
* Alta baja modificación Roles: un usuario de Spor tiene que poder crear, modificar, eliminar los roles de las aplicaciones.