### Diagrama de casos de uso:
![Tux, the Linux mascot](https://user-images.githubusercontent.com/11638658/46235801-6429dd80-c352-11e8-97c6-12113f5db885.png)

### Casos de uso
* Crear un nuevo usuario cliente: una aplicación-cliente tiene que poder crear un nuevo usuario y así poder ingresar a SPOR y mantener sus datos.
* Autenticar con Auth-0: un cliente tiene que ingresar a la aplicación identificandose con el servicio de auth-0.
* Obtener llave identificatoria única: cuando una aplicación-cliente crea un usuario, este debe tener una llave identificadora, es decir un api-key que lo identifique.
* Crear un nuevo usuario calificador: Un cliente tiene que poder crear un nuevo usuario calificador o calificable, este usuario solo le pertenece a este cliente.
* Crear una calificacion entre dos usuario calificadores: una aplicación cliente tiene que poder crear una calificacion pendiente entre dos usuarios que fueron creados por ella misma.
* Obtener calificaciones de un usuario: un cliente tiene que poder pedir todas las calificaciones de un usuario
* Obtener calificaciones pendientes de un usuario: un cliente tiene que poder pedir todas las calificaciones pendiente de un usuario
* Resolver calificaciones entre dos usuarios: un cliente tiene que poder darle un valor a una calificacion pendiente entre dos usuarios.