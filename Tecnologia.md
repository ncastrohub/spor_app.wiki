#### Lenguajes y Frameworks
##### Para implementar el dominio: 
>Python y Flask como microframework de programación de apis, además se va a utilizar SqlAlchemy como Orm.
##### Para implementar la persistencia, 
>PostgreSQL como motor de base de datos relacional.
##### Para implementar la interfaz de usuario: 
>Angular 6

#### Arquitectura: 
>en principio la idea es tener una arquitectura de 2 aplicaciones, una backend que expondrá un API y una frontend que va a servir como backoffice para dar de alta un nuevo cliente. Los datos van a estar centralizados y la lógica de negocio va a estar en la aplicación backend por lo que el cliente Web va a ser liviano.
La autenticación de los usuarios se va a realizar mediante el servicio o-Auth

#### Herramientas
##### Versionado:
>Git hosteado en GitHub

##### Integracion Continua & Deploy Continuo:
> Travis

##### Clean Code
> Codacy

##### Cloud Service
> Heroku

##### Empaquetamiento
> Docker
