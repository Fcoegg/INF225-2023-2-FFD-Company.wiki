1. Recurso: Datos
* Servicio: Consultar datos
* Verbo HTTP: GET
* Códigos de respuesta posibles:
* 200 OK: Cuando se encuentran y se devuelven los datos solicitados.
* 404 Not Found: Cuando no se encuentran datos para los criterios de consulta proporcionados.

2.  Recurso: Filtros de Consulta
* Servicio: Aplicar filtros de consulta
* Verbo HTTP: POST (ya que estás enviando datos para aplicar filtros)
* Códigos de respuesta posibles:
* 200 OK: Cuando se aplican con éxito los filtros y se devuelven los datos filtrados.
* 400 Bad Request: Cuando la solicitud para aplicar filtros contiene datos incorrectos o está malformada.

3. Recurso: Ordenar Datos
* Servicio: Ordenar datos
* Verbo HTTP: POST (ya que estás enviando datos para especificar el orden)
* Códigos de respuesta posibles:
* 200 OK: Cuando se ordenan con éxito los datos y se devuelven en el nuevo orden especificado.
* 400 Bad Request: Cuando la solicitud para ordenar datos contiene datos incorrectos o está malformada.

4. Recurso: Consulta Avanzada
* Servicio: Realizar consulta avanzada
* Verbo HTTP: POST (ya que estás enviando datos para realizar una consulta avanzada)
* Códigos de respuesta posibles:
* 200 OK: Cuando se realiza con éxito la consulta avanzada y se devuelven los resultados.
* 400 Bad Request: Cuando la solicitud para la consulta avanzada contiene datos incorrectos o está malformada.

5. Recurso: Información Detallada
* Servicio: Obtener información detallada
* Verbo HTTP: GET
* Códigos de respuesta posibles:
* 200 OK: Cuando se encuentra y se devuelve la información detallada para un conjunto específico de datos.
* 404 Not Found: Cuando no se encuentra información detallada para los criterios de consulta proporcionados.