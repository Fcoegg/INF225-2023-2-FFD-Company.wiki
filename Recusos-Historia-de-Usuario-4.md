1. Recurso: Datos Geoespaciales
* Servicio: Obtener datos geoespaciales
* Verbo HTTP: GET
* Códigos de respuesta posibles:
* 200 OK: Cuando se obtienen con éxito los datos geoespaciales.
* 404 Not Found: Cuando no se encuentran datos geoespaciales para la ubicación solicitada.

2. Recurso: Mapa Interactivo
* Servicio: Generar mapa
* Verbo HTTP: GET
* Códigos de respuesta posibles:
* 200 OK: Cuando se genera con éxito el mapa interactivo con los datos proporcionados.
* 400 Bad Request: Cuando la solicitud para generar el mapa contiene datos incorrectos o está malformada.

3. Recurso: Pines o Marcadores en el Mapa
* Servicio: Agregar pines o marcadores
* Verbo HTTP: POST (ya que estás enviando datos para crear un nuevo marcador)
* Códigos de respuesta posibles:
* 201 Created: Cuando se crea con éxito un nuevo marcador en el mapa.
* 400 Bad Request: Cuando la solicitud para agregar un marcador contiene datos incorrectos o está malformada.

4. Recurso: Información Detallada del Marcador
* Servicio: Consultar información detallada del marcador
* Verbo HTTP: GET
* Códigos de respuesta posibles:
* 200 OK: Cuando se encuentra y se devuelve la información detallada del marcador.
* 404 Not Found: Cuando no se encuentra información para el marcador solicitado.

5. Recurso: Capas de Mapa
* Servicio: Gestionar capas de mapa
* Verbo HTTP: GET, POST, PUT, DELETE (dependiendo de las operaciones de gestión que admitas)
* Códigos de respuesta posibles:
* 200 OK: Cuando las operaciones de gestión de capas se realizan con éxito.
* 400 Bad Request: Cuando la solicitud para gestionar capas contiene datos incorrectos o está malformada.