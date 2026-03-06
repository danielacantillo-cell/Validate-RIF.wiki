

---

# Automatización: Workflows de n8n

n8n actúa como el **orquestador central** del sistema. Mientras que la API de FastAPI se encarga de la lógica pesada y el scraping, n8n gestiona la entrada de datos, el monitoreo de los estados y las notificaciones finales.

## 1. Arquitectura de Orquestación
El sistema utiliza dos flujos de trabajo principales para garantizar que el procesamiento masivo sea robusto y no se pierda información.

---

## 2. Workflow 1: Ingesta y Disparo de Lote
Este flujo se encarga de recibir la carga de datos (Input) y registrarla en la API.

### Funcionamiento:
1.  **Trigger:** Puede ser un Webhook (HTTP Request), la lectura de un archivo Excel/CSV en una carpeta local, o un formulario.
2.  **Transformación:** El nodo de función convierte los datos de entrada al formato JSON requerido por la API (`BatchRequest`).
3.  **Llamada a API:** Envía los datos a `POST /v1/extraer`.
4.  **Gestión de Batch ID:** Recibe el `id_lote` generado por la API y lo almacena en una base de datos de seguimiento o lo envía al usuario.

### Criterio de Aceptación:
*   [x] Generación de `batch_id` tras recibir el input.
*   [x] Trazabilidad completa del lote desde el inicio.

---

## 3. Workflow 2: Polling de Estado y Manejo de Fallos
Dado que el procesamiento del SENIAT es asíncrono, n8n realiza consultas recurrentes (polling) para saber cuándo ha terminado el trabajo.

### Estructura del Flujo:
*   **Nodo Wait:** El flujo espera 1 minuto entre cada consulta para no saturar la API.
*   **Consulta de Estatus:** Llama a `GET /v1/consultar/{batch_id}`.
*   **Lógica de Decisión (Switch/If):**
    *   **Si `PROCESANDO`:** Vuelve al nodo de espera.
    *   **Si `FINALIZADO`:** Dispara el nodo de descarga de resultados y notifica al usuario.
    *   **Si `ERROR`:** Ejecuta la rama de manejo de fallos.

### Robustez y Reintentos:
*   **Timeout:** Si el lote no termina en un tiempo máximo definido (ej: 2 horas), el flujo se detiene y envía una alerta crítica.
*   **Ramas de Error:** Si la API devuelve un error de red, n8n aplica sus propios reintentos automáticos (3 intentos con intervalo de 5 segundos).

---

## 4. Guía de Importación y Configuración 

Para poner en marcha los flujos en una nueva instancia de n8n:

1.  **Archivos:** Localiza los archivos `.json` en la carpeta `/workflows` del repositorio.
2.  **Importar:** En la interfaz de n8n, ve a **Workflows > Import from File**.
3.  **Credenciales:**
    *   Crea una credencial de tipo **Header Auth**.
    *   Nombre: `X-API-KEY`.
    *   Valor: La clave configurada en el archivo `.env` de tu API.
4.  **Variables:** Ajusta la URL base de la API (por defecto `http://fastapi_app:8000/v1`).

---

## 5. Casos de Prueba y Evidencia (DoD)

### Prueba de Ingesta Real:
*   **Input:** Archivo Excel con 50 RIFs.
*   **Resultado:** Generación exitosa de UUID y comienzo de procesamiento en los logs de FastAPI.

### Prueba con Falla Simulada:
*   **Escenario:** Se apaga el servicio de la API durante el polling.
*   **Resultado:** El flujo de n8n entra en la rama de error, realiza los reintentos configurados y finalmente envía una notificación de "Servicio No Disponible".

---

## 6. Checklist de Automatización

| Requerimiento | Implementado |
| :--- | :---: |
| Generación automática de `batch_id` | ✅ |
| Polling robusto con nodo Wait | ✅ |
| Manejo de ramas Error/Retry | ✅ |
| Notificación de finalización | ✅ |
| Exportación de workflow disponible | ✅ |

---
