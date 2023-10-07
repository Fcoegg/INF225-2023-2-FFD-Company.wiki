1. Recurso: Registro de Infracciones
* Servicio: Consultar infracciones
* Verbo HTTP: GET
* Códigos de respuesta posibles:
* 200 OK (cuando se encuentra y se devuelve la información de infracciones)
* 404 Not Found (cuando no se encuentra información de infracciones)

2. Recurso: Cálculo de Montos de Multas
* Servicio: Calcular monto de multa
* Verbo HTTP: POST
* Códigos de respuesta posibles:
* 201 Created (cuando se crea con éxito un nuevo registro de multa con el monto calculado)
* 400 Bad Request (cuando la solicitud de cálculo es incorrecta o malformada)

3. Recurso: Estimación de Ingresos
* Servicio: Estimar ingresos
* Verbo HTTP: GET
* Códigos de respuesta posibles:
* 200 OK (cuando se generan con éxito estimaciones de ingresos)
* 400 Bad Request (cuando la solicitud de estimación es incorrecta o malformada)

4. Recurso: Datos de Ingresos Obtenidos
* Servicio: Consultar ingresos obtenidos
* Verbo HTTP: GET
* Códigos de respuesta posibles:
* 200 OK (cuando se encuentra y se devuelve la información de ingresos obtenidos)
* 404 Not Found (cuando no se encuentra información de ingresos obtenidos)

5. Recurso: Gráficos de Visualización
* Servicio: Generar gráficos
* Verbo HTTP: POST
* Códigos de respuesta posibles:
* 201 Created (cuando se crea con éxito un nuevo gráfico)
* 400 Bad Request (cuando la solicitud para generar el gráfico es incorrecta o malformada)

6. Recurso: Tiempo Estimado
* Servicio: Calcular tiempo estimado
* Verbo HTTP: POST
* Códigos de respuesta posibles:
* 200 OK (cuando se calcula con éxito el tiempo estimado)
* 400 Bad Request (cuando la solicitud para el cálculo del tiempo es incorrecta o malformada)