1. Recurso: Entrada de Datos
* Servicio: Enviar datos
* Verbo HTTP: POST (ya que estás enviando datos para crear un nuevo registro)
* Códigos de respuesta posibles:
* 201 Created: Cuando se crea con éxito un nuevo registro de datos en el sistema.
* 400 Bad Request: Cuando la solicitud de entrada de datos contiene datos incorrectos o malformados.
* 401 Unauthorized: Cuando el usuario no está autorizado para realizar la entrada de datos.
* 403 Forbidden: Para denegar el acceso si el usuario tiene acceso restringido a la funcionalidad de entrada de datos.

2. Recurso: Consulta de Datos
* Servicio: Consultar datos
* Verbo HTTP: GET
* Códigos de respuesta posibles:
* 200 OK: Cuando se encuentra y se devuelve la información solicitada.
* 404 Not Found: Cuando no se encuentra la información solicitada.

3. Recurso: Actualización de Datos
* Servicio: Actualizar datos
* Verbo HTTP: PUT o PATCH (dependiendo de si estás actualizando todos los campos o solo algunos)
* Códigos de respuesta posibles:
* 200 OK: Cuando la actualización se realiza con éxito.
* 400 Bad Request: Cuando la solicitud de actualización de datos contiene datos incorrectos o malformados.
* 404 Not Found: Cuando no se encuentra la información que se desea actualizar.

4. Recurso: Eliminación de Datos
* Servicio: Eliminar datos
* Verbo HTTP: DELETE
* Códigos de respuesta posibles:
* 204 No Content: Cuando se elimina con éxito la información solicitada.
* 404 Not Found: Cuando no se encuentra la información que se desea eliminar.