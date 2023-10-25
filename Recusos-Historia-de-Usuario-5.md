1. Recurso: Inicio de Sesión
* Servicio: Iniciar sesión
* Verbo HTTP: POST (ya que estás enviando datos de inicio de sesión)
* Códigos de respuesta posibles:
* 200 OK: Cuando las credenciales de inicio de sesión son correctas y el usuario se autentica con éxito.
* 400 Bad Request: Cuando la solicitud de inicio de sesión contiene datos incorrectos o malformados.
* 401 Unauthorized: Cuando las credenciales de inicio de sesión son incorrectas, lo que significa que el usuario no está autorizado para acceder.
* 403 Forbidden: Para denegar el acceso si hay restricciones adicionales más allá de las credenciales, como acceso temporalmente bloqueado.

2. Recurso: Cambio de Contraseña
* Servicio: Cambiar contraseña
* Verbo HTTP: POST o PUT (dependiendo de la implementación)
* Códigos de respuesta posibles:
* 200 OK: Cuando la contraseña se cambia con éxito.
* 400 Bad Request: Cuando la solicitud para cambiar la contraseña contiene datos incorrectos o malformados.
* 401 Unauthorized: Cuando las credenciales actuales son incorrectas, lo que significa que el usuario no está autorizado para cambiar la contraseña.

3. Recurso: Cierre de Sesión
* Servicio: Cerrar sesión
* Verbo HTTP: POST o DELETE (dependiendo de la implementación)
* Códigos de respuesta posibles:
* 200 OK: Cuando el usuario cierra la sesión con éxito.
* 401 Unauthorized: Para casos en los que el usuario intenta cerrar la sesión sin haber iniciado sesión previamente.