Para la prueba de concepto se decidio encarar lo siguiente:

### Objetivos

#### Funcionalidad: 
* Poder generar un api_key identificatoria y con esto permitir crear usuarios y calificaciones y a su vez, poder resolver las mismas.
* Interacción entre una aplicación web y un servidor mediante Http.

#### Casos de uso:

![poc user cases](http://www.plantuml.com/plantuml/img/ZP112eGm34NtEKMMuy8xU8SvW6JQgC7QbZGACdZtwJ3WGX1c5vB__l-aAqPgwn8Wy61e2LN6oT2BiZD94SeiCPFIWfdSJ2C_RG-CtpF5CJ30EU8R42ddtlF68MLMR5jyE6NIkXUSUM_WW2jYawZlQuZjVSLFo1WT1Hd4aQjLcXjfUXd7clMFzjTbBIkff7AdKYufRDLoZNInFQ3ZwEl3FW00)

Resolver una calificación: una aplicación de terceros tiene que poder resolver una calificación.
Crear usuarios: una aplicación de terceros tiene que poder crear usuarios para poder luego crear calificaciones entre ellos.
Obtener calificación: una aplicación de terceros tiene que poder obtener las calificaciones creadas.
Crear calificación: una apliacación de terceros tiene que poder crear una calificación pendiente.

Crear api_key: se tiene que poder obtener una api_key única identificatoria.

#### Tecnología:

* Tener una api rest mínima, probando:
    * manejo de python flask rest framework.
    * manejo de los contenedores de docker.
    * manejo de SqlAlchemy Orm.
    * manejo de PostgreSql

* Tener un frontend probando:
    * manejo de Angular v6
    * poder comunicarse con el servidor y poder impactar en la base de datos.


