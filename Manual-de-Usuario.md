
**Acceso al Ecosistema**

1. El sistema corre localmente y puedes acceder a través de tu navegador (Chrome o Edge):  
2. Panel de Automatización (n8n): [http://localhost:5678](http://localhost:5678)  
3. Aquí creas y ejecutas los flujos de trabajo.  
4. Documentación de la API (Swagger): http://localhost:8000/docs  
   Aquí puedes probar manualmente los endpoints de validación y extracción.

**Modos de Trabajo**

***Modo Individual (Uso Local)***  
Ideal para procesar datos pesados o realizar pruebas privadas. Usas toda la potencia de tu procesador.

* Acceso: Siempre a través de localhost.

***Modo Colaborativo (Servidor Central)***  
Para flujos oficiales del equipo y consultas rápidas.

* Acceso: [http://\[IP\_DEL\_SERVIDOR\]:5678](http://[IP_DEL_SERVIDOR]:5678)

* Ventaja: No consume recursos de tu PC y el historial es compartido.

**Uso de la API**   
API personalizada en FastAPI para el procesamiento lógico y extracción de datos fiscales. El sistema está diseñado para manejar procesos masivos de validación y consulta de RIFs de forma independiente.

 **Guía Rápida de Uso (Procesar RIFs)**

         El sistema opera mediante dos motores independientes que pueden trabajar en conjunto o por separado:

* **Módulo de Validación Matemática:** Realiza una verificación algorítmica instantánea para confirmar si la estructura del RIF es legalmente posible, filtrando registros erróneos sin necesidad de conexión externa.  
* **Módulo de Extracción Inteligente:** Ejecuta la consulta automatizada ante el portal del SENIAT. Este proceso incluye:  
  * Resolución de Captcha mediante IA: Uso de Mistral AI para el descifrado visual de seguridad sin intervención humana.  
  * Consulta en Tiempo Real: Obtención de datos oficiales (Nombre, Condición, Actividad Económica).

**Flujo de Trabajo:**

1. Inicio: Carga de datos vía ítem formato JSON a través del nodo de entrada en n8n.  
2. Procesamiento: El sistema valida y/o extrae la información de forma automatizada.

Control y Cierre: Monitoreo del estatus del lote mediante su ID único y descarga de resultados finales una vez concluido el proceso.

**Endpoints Principales (API RIF)**

La API permite separar la lógica matemática de la consulta oficial al SENIAT para optimizar tiempos.

**A. Validación Matemática**

Verifica si un RIF es válido según el algoritmo oficial de dígitos de control. No consulta internet.

**Endpoint:** POST:  http://\[IP\_DEL\_SERVIDOR\]/v1/validar

**Función:** Limpieza rápida de bases de datos.

**Input:**   {  
                  "items": \[  
                  { "rif": "J-14985359-2" },  
                  { "rif": "J--2957509-2" }  
                  \],  
                 "retention\_hours": 24  
                }

***Respuesta:*** Determina si el RIF es VÁLIDO o INVÁLIDO basándose en su dígito verificador.

**B. Extracción y Consulta Completa (SENIAT \+ IA)**

Realiza la consulta oficial en el portal del SENIAT para obtener datos del contribuyente.

**Endpoint:** POST:   http://\[IP\_DEL\_SERVIDOR\]/v1/extraer

**Función:** Obtención de datos reales y actualizados.  
**Input**: {  
  "items": \[,  
    { "rif": "V561609900" },  
    { "rif": "V578140200" },  
    { "rif": "J002823763" }  
  \],  
  "retention\_hours": 24  
}

**Proceso Interno:**

Consulta al portal del SENIAT.

Resolución de Captcha: Si el portal presenta un desafío, se invoca automáticamente a Mistral AI para resolverlo mediante visión artificial.

Respuesta: Nombre/Razón Social, Condición (Activo/Inactivo), Actividad Económica y RIF Normalizado.

**C. Consulta de Lotes (Procesamiento Masivo)**

Para consultar un lote grande de RIFs sin bloquear la conexión.

**Endpoint:** GET http://\[IP\_DEL\_SERVIDOR\]//v1/consultar/{id\_lote}

**Función:** Consultar el progreso de una carga masiva enviada desde n8n.

**Métricas:** Muestra cantidad de registros completados, fallidos y porcentaje de avance.

**D. Reporte de Fallidos (Logs y Reintentos)**

Diseñado específicamente para la gestión de errores y el monitoreo de calidad desde n8n.

**Endpoint:** GET http://\[IP\_DEL\_SERVIDOR\]/v1/consultar/{id\_lote}

**Función:** Recupera exclusivamente los registros que no pudieron ser procesados exitosamente.

**Información Proporcionada:**  
RIF Original: El dato que causó el problema.

**Mensaje de Error:** Detalle técnico de por qué falló (ej. "Captcha Inválido", "Portal SENIAT Caído", "RIF No Encontrado").  
**Uso en n8n:** Este endpoint permite que el flujo de n8n genere alertas con la lista exacta de errores al equipo técnico para su revisión o reintento manual

**D. Consulta  de Resultados** 

Una vez el lote alcanza el estatus de "Finalizado", se puede recuperar la data consolidada.

**Endpoint:** GET  http://\[IP\_DEL\_SERVIDOR\]/v1/consultar/{id\_lote}/resultados

**Función:** Recupera todos los registros del lote (exitosos y fallidos) en formato JSON.

**Uso en n8n:** Ideal para el nodo final que transforma los resultados en un archivo Excel o los inserta en otra base de datos.

***Todas las peticiones a la API deben incluir una cabecera de seguridad para prevenir accesos no autorizados:***

**Header:** X-API-KEY

**Valor:** *`NYIyvUxYxFJ3gABoPUABoS58FO6gxQiN`*

**Gestión de Timeouts**  
Debido a la naturaleza de los servicios externos involucrados (Portal SENIAT e Inteligencia Artificial), es fundamental comprender la gestión de tiempos del sistema:

**Latencia Estimada**

* Validador y Auditor de RIFs: \< 50ms (Instantáneo).  
* Consulta con Captcha e IA: Entre 10 y 20 segundos por RIF. Este tiempo incluye la carga del portal oficial, la detección del captcha, el envío al modelo de  AI y la extracción de la ficha técnica.  
* En n8n:   
- **Peticiones Individuales:** Al usar el nodo "HTTP Request" para un solo RIF, configura el Timeout en 60 segundos para evitar cortes prematuros en momentos de alta latencia del SENIAT.  
- **Procesamiento Masivo**: Se debe calcular un tiempo de espera de 20 segundos por cada petición enviada dentro del flujo de procesamiento. Máximo estimado por lote  40.000 segundos.   
* **Procesamiento Asíncrono:** Para lotes grandes (ej. \+100 RIFs), la API procesa los registros en segundo plano. Esto evita que la conexión se caiga. El usuario solo debe esperar a que el estatus del lote sea "Finalizado" para descargar los resultados.

**Resiliencia**  
Si el SENIAT no responde en más de 20 segundos, el sistema marcará ese RIF específico como ERROR\_TIMEOUT, permitiendo que el resto del lote continúe sin detenerse.

**Límites y Restricciones de Lotes Masivos**  
Para garantizar la estabilidad del servidor, evitar el bloqueo de IPs por parte del portal oficial y optimizar el uso de la Inteligencia Artificial, se han definido los siguientes límites:

**Capacidad Máxima del Lote**

* Límite por Lote: El sistema admite un máximo de 2,000 registros por cada lote enviado.

Este tope asegura que el motor pueda gestionar la cola de peticiones sin saturar la memoria del contenedor y permite una gestión de errores más limpia.

**Recomendaciones para Cargas Superiores**  
Si necesitas procesar una base de datos de, por ejemplo, 10,000 registros:

- **Fraccionamiento**: Divide la carga en 5 lotes de 2,000 registros cada uno desde n8n.  
- **Escalonamiento**: Envía el siguiente lote una vez que el anterior haya alcanzado el estatus de "Finalizado".  
- **Monitoreo**: Utiliza el endpoint de “Reporte de Fallidos” después de cada lote para identificar si el portal oficial ha comenzado a denegar acceso por exceso de consultas.

