
 RIF  Validator API (SENIAT + Mistral OCR)

##  Descripción
Esta API es una solución robusta para la validación y extracción masiva de datos fiscales en Venezuela. Permite verificar la validez matemática del RIF (Registro de Información Fiscal) y realizar scraping automatizado en el portal del **SENIAT**, utilizando Inteligencia Artificial (**Mistral OCR**) para resolver captchas de forma precisa.

El sistema está diseñado para manejar cargas masivas de hasta **2000 registros** por lote, garantizando la privacidad de los datos mediante una política de **persistencia temporal de 24 horas**.

---

##  Arquitectura del Sistema

El proyecto sigue una arquitectura de microservicio orientada a procesos asíncronos:

1.  **Capa de Entrada (API REST):** Construida con **FastAPI**, encargada de la seguridad (X-API-KEY), validación de esquemas JSON y gestión de endpoints.
2.  **Capa de Lógica (Servicios):**
    *   **Validador Matemático:** Algoritmo basado en Módulo 11 para verificar el Dígito Verificador (DV).
    *   **Motor de Extracción:** Cliente HTTP que gestiona sesiones con el SENIAT y coordina con Mistral AI para la resolución de captchas.
3.  **Capa de Persistencia:** Base de datos **PostgreSQL** que almacena lotes e ítems con borrado automático programado.
4.  **Procesamiento Asíncrono:** Gestión de tareas en segundo plano para procesar lotes masivos sin bloquear la respuesta al usuario.

---

##  Stack Tecnológico

*   **Lenguaje:** Python 3.9+
*   **Framework API:** FastAPI / Uvicorn
*   **Base de Datos:** PostgreSQL
*   **OCR (IA):** Mistral AI (`mistral-ocr-latest`)
*   **Web Scraping:** Requests + BeautifulSoup4
*   **Gestión de Datos:** Pandas + OpenPyXL (Excel/CSV)

---

## Endpoints Principales

| Método | Endpoint | Descripción | Formato Salida |
| :--- | :--- | :--- | :--- |
| `POST` | `/v1/validar` | Validación matemática inmediata. | Excel (.xlsx) |
| `POST` | `/v1/extraer` | Inicia extracción en SENIAT (Asíncrono). | JSON (ID Lote) |
| `GET` | `/v1/consultar/{id}` | Consulta estatus y progreso del lote. | JSON (Resumen) |
| `GET` | `/v1/descargar/{id}` | Descarga de resultados finalizados. | CSV |

---

##  Reglas de Negocio Críticas

1. **Formato Estricto:** No se aceptan RIFs con guiones (`-`). El sistema arroja un error `400 Bad Request` inmediato si detecta caracteres no alfanuméricos.
2. **Seguridad:** Todas las peticiones deben incluir el header `X-API-KEY`. Las llaves se validan contra la tabla de `usuarios` en la base de datos.
3. **Persistencia Temporal:** Toda la información fiscal extraída se elimina automáticamente de la base de datos **24 horas** después de la creación del lote para proteger la privacidad.
4. **Resiliencia OCR:** El sistema realiza hasta **5 intentos** de resolución de captcha antes de marcar un ítem como error.

---

## 📂 Estructura del Proyecto

```text
/
├── app/
│   ├── api/            # Controladores y Endpoints
│   ├── core/           # Configuración (.env) y Seguridad
│   ├── db/             # Modelos y Sesión de Base de Datos
│   ├── services/       # Lógica (RIF Math, Seniat Scraper)
│   ├── schemas/        # Modelos Pydantic (JSON Validation)
│   └── main.py         # Punto de entrada de la aplicación
├── docs/               # Documentación detallada (DB, API)
├── .env.example        # Plantilla de variables de entorno
├── requirements.txt    # Dependencias del proyecto
└── Dockerfile          # Empaquetado para despliegue
```

---

## Instalación y Despliegue Rápido

### 1. Clonar y Configurar
```bash
git clone https://github.com/tu-usuario/rif-validator-api.git
cd rif-validator-api
cp .env.example .env
```

### 2. Configurar Variables de Entorno (.env)
```env
API_KEY=tu_token_seguro
MISTRAL_API_KEY=tu_llave_mistral
DB_URL=postgresql://user:pass@localhost/rif_validator_db
```

### 3. Ejecutar con Docker
```bash
docker-compose up --build
```
*El servicio estará disponible en `http://localhost:8000` con documentación interactiva en `/docs`.*

---

## Diccionario de Estados de Lote

* **PROCESANDO:** El sistema está resolviendo captchas y extrayendo data.
* **FINALIZADO:** Todos los registros han sido procesados (éxito o error).
* **ERROR:** Fallo crítico en el procesamiento del lote.

---

## Licencia y Uso
Este sistema está diseñado para uso administrativo y fiscal. El uso de este software para scraping masivo debe cumplir con los términos y condiciones del portal fuente (SENIAT).
