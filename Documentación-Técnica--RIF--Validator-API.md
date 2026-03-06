
---

# Documentación Técnica: RIF Validator API (SENIAT + Mistral OCR)

## 1. Descripción General
Esta API es una solución robusta para la validación y extracción masiva de datos fiscales en Venezuela. Permite verificar la validez matemática del RIF (Registro de Información Fiscal) y realizar scraping automatizado en el portal del SENIAT, utilizando **Mistral OCR** (Inteligencia Artificial) para resolver captchas de forma precisa.

El sistema está diseñado para manejar cargas masivas de hasta **2000 registros por lote**, garantizando la integridad mediante persistencia incremental y seguridad mediante middleware de API Key.

---

## 2. Arquitectura y Diagrama de Flujo
El sistema utiliza una arquitectura asíncrona basada en tareas de fondo (Background Tasks) para no bloquear al usuario durante el procesamiento de lotes grandes.

```mermaid
graph TD
    A[Cliente / n8n] -->|POST + X-API-KEY| B(FastAPI Middleware)
    B -->|Valida| C{¿Contrato OK?}
    C -->|No| D[400 Bad Request]
    C -->|Sí| E[Generar batch_id & Guardar DB]
    E --> F[Respuesta 202 Accepted]
    E --> G[Worker Background Tasks]
    G --> H[Mistral OCR: Resuelve Captcha]
    H --> I[Scraping SENIAT]
    I --> J[Guardado Incremental DB]
    J --> K[Finalizar Lote]
```

---

## 3. Configuración del Entorno
La configuración se gestiona mediante variables de entorno para garantizar la seguridad (Hardening).

| Variable | Descripción | Valor Ejemplo |
| :--- | :--- | :--- |
| `FASTAPI_API_KEY` | Token para el middleware de seguridad | `sk_live_...` |
| `MISTRAL_API_KEY` | API Key para Mistral AI OCR | `ftG8Ibun...` |
| `MAX_CONCURRENCY` | Límite de hilos simultáneos (Rate Limit) | `5` |
| `DB_URL` | Conexión asíncrona a PostgreSQL | `postgresql+asyncpg://...` |

---

## 4. Especificación de Endpoints y Contratos

### Autenticación
Todas las peticiones deben incluir el header:
`X-API-KEY: <tu_token_seguro>`

### Endpoints Principales

| Método | Endpoint | Función | Salida |
| :---   | :--- | :--- | :--- |
|`POST`  | `/v1/validar`|	Validación matemática inmediata |  `200 OK` (JSON) |
| `POST` | `/v1/extraer` | Inicia procesamiento de lote masivo | `202 Accepted` + `id_lote` |
| `GET`  | `/v1/consultar/{id}` | Métricas de progreso y estatus | `200 OK` (JSON) |
| `GET`  | `/v1/consultar/{id}/resultados` | Obtiene la data fiscal extraída | `200 OK` (JSON) |

### Manejo de Errores Estándar (DoD)
El sistema responde con códigos HTTP estándar y un cuerpo informativo:

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Error en el campo 'items': El lote no puede exceder los 2000 registros.",
  "detail": "Longitud de lista: 2500"
}
```

---

## 5. Integración OCR y Resiliencia
El sistema integra **Mistral OCR** (`mistral-ocr-latest`) para la resolución de captchas, aplicando técnicas de resiliencia:

*   **Estrategia de Reintentos:** Si el portal del SENIAT rechaza el captcha, el sistema aplica un **Exponential Backoff** (esperas de 2s, 4s, 8s, 16s) hasta un máximo de 5 intentos por ítem.
*   **Rate Limit:** Controlado mediante un semáforo asíncrono para evitar el bloqueo de la IP del servidor.
*   **Parsing:** El output HTML del SENIAT se procesa mediante BeautifulSoup para extraer: Nombre/Razón Social, Firma Personal, Actividad Económica y Condición.

---

## 6. Procesamiento Batch (Worker)
El procesamiento se realiza de forma incremental para asegurar que no se pierdan datos en caso de fallo crítico.

*   **Batch ID:** Cada solicitud genera un UUID único para trazabilidad.
*   **Persistencia Incremental:** Cada RIF procesado se guarda inmediatamente en la tabla `items_rif`, actualizando el contador de éxito o error.
*   **Métricas:** El endpoint de consulta devuelve el porcentaje de progreso calculado en tiempo real:
    `Progreso % = (Completados + Fallidos) / Total`

---

## 7. Automatización con n8n
El sistema está diseñado para interactuar con dos flujos de trabajo en n8n:
1.  **Workflow de Ingesta:** Transforma archivos Excel/CSV en JSON y dispara la API.
2.  **Workflow de Polling:** Consulta el estado del lote recursivamente y maneja notificaciones de error si el tiempo de procesamiento excede los límites (Timeout).

---
