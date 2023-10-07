1. Recurso: Registro de Infracciones
 * Servicio: Consultar infracciones
 * Verbo HTTP: GET
 * Descripción: Este servicio permite a los usuarios del equipo financiero consultar el registro de infracciones y acceder a la información relacionada con cada infracción.

2. Recurso: Cálculo de Montos de Multas
 * Servicio: Calcular monto de multa
 * Verbo HTTP: POST (ya que se están realizando cálculos)
 * Descripción: Este servicio recibe los detalles de una infracción y realiza cálculos para determinar el monto de la multa asociada a esa infracción.

3. Recurso: Estimación de Ingresos
 * Servicio: Estimar ingresos
 * Verbo HTTP: GET
 * Descripción: Este servicio proporciona estimaciones de ingresos esperados en función de los datos de infracciones y los lapsos de tiempo que se ingresan como parámetros.

4. Recurso: Datos de Ingresos Obtenidos
 * Servicio: Consultar ingresos obtenidos
 * Verbo HTTP: GET
 * Descripción: Este servicio permite a los usuarios obtener datos sobre los ingresos reales obtenidos en lapsos de tiempo específicos.

5. Recurso: Gráficos de Visualización
 * Servicio: Generar gráficos
 * Verbo HTTP: POST (si deseas generar gráficos basados en datos específicos)
 * Descripción: Este servicio toma los datos de estimación de ingresos esperados y los ingresos obtenidos y genera gráficos o visualizaciones para que los miembros del equipo financiero puedan analizar la información de manera más efectiva.

6. Recurso: Tiempo Estimado

 * Servicio: Calcular tiempo estimado
 * Verbo HTTP: POST (si se requiere calcular el tiempo estimado)
 * Descripción: Este servicio calcula el tiempo estimado necesario para obtener ingresos basados en los datos ingresados y las estimaciones de ingresos.