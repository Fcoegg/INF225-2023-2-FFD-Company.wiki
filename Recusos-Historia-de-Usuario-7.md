1. Recurso: Notificaciones
* Servicio: Enviar notificación
* Verbo HTTP: POST (ya que estás enviando datos para crear y enviar una notificación)
* Códigos de respuesta posibles:
* 201 Created: Cuando se crea y envía con éxito una nueva notificación.
* 400 Bad Request: Cuando la solicitud de notificación contiene datos incorrectos o está malformada.
* 401 Unauthorized: Si el usuario o la aplicación que intenta enviar la notificación no está autorizado.
* 403 Forbidden: Para denegar el acceso si el usuario o la aplicación tiene acceso restringido a la funcionalidad de envío de notificaciones.

2. Recurso: Consulta de Notificaciones
* Servicio: Consultar notificaciones
* Verbo HTTP: GET
* Códigos de respuesta posibles:
* 200 OK: Cuando se encuentran y se devuelven las notificaciones solicitadas.
* 404 Not Found: Cuando no se encuentran notificaciones para el usuario o el criterio especificado.

3. Recurso: Actualización del Estado de Notificaciones
* Servicio: Actualizar estado de notificación
* Verbo HTTP: PUT o PATCH (dependiendo de si estás actualizando todos los campos o solo algunos)
* Códigos de respuesta posibles:
* 200 OK: Cuando se actualiza con éxito el estado de la notificación (por ejemplo, cuando se marca como leída).
* 400 Bad Request: Cuando la solicitud de actualización contiene datos incorrectos o está malformada.
* 404 Not Found: Cuando la notificación no se encuentra.

4. Recurso: Eliminación de Notificaciones
* Servicio: Eliminar notificación
* Verbo HTTP: DELETE
* Códigos de respuesta posibles:
* 204 No Content: Cuando se elimina con éxito una notificación.
* 404 Not Found: Cuando la notificación no se encuentra.