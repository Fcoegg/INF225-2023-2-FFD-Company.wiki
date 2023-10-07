1.  Recurso: Información de Infracción
  * Servicio: Obtener información de la infracción
  * Verbo HTTP: GET
  * Códigos de respuesta posibles:
*   * 200 OK (cuando se encuentra la información de la infracción)
*   * 404 Not Found (cuando no se encuentra la información de la infracción)

2.  Recurso: Registro de Infracción
  * Servicio: Registrar nuevo usuario
  * Verbo HTTP: POST
  * Códigos de respuesta posibles:
*   * 201 Created (cuando se acepta el registro de una nueva infracción)
*   * 400 Bad Request (cuando se rechaza el registro debido a datos inválidos)

3.  Recurso: Actualización de Datos de Infracciones
  * Servicio: Actualizar datos de las Infracciones
  * Verbo HTTP: PUT
  * Códigos de respuesta posibles:
*   * 200 OK (cuando se acepta la actualización de datos de la infracción)
*   * 400 Bad Request (cuando se rechaza la actualización debido a datos inválidos)

4.  Recurso: Portal de Pagos
  * Servicio: Realizar pago
  * Verbo HTTP: POST (ya que estás enviando datos para realizar una acción)
  * Códigos de respuesta posibles:
*   * 302 Found (para redirigir al usuario a la página de pago externa, junto con la URL de redirección)
*   * 200 OK (cuando el usuario regresa de la página de pago externa después de realizar un pago exitoso)

5.  Recurso: Confirmación de Pago
  * Servicio: Confirmar estado del pago
  * Verbo HTTP: GET (para verificar si el pago se realizó con éxito)
  * Códigos de respuesta posibles:
*   * 200 OK (cuando el pago se ha confirmado como exitoso)
*   * 401 Unauthorized (cuando el pago no se ha confirmado como exitoso)
