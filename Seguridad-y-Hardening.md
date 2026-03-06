
---

# Seguridad y Hardening 

Este documento describe las medidas de seguridad aplicadas al ecosistema **RIF Validator** para mitigar riesgos de acceso no autorizado, inyección de datos y denegación de servicio.

## 1. Seguridad a Nivel de Aplicación (API)

### Autenticación por API Key (Middleware)
*   **Mecanismo:** Todas las rutas bajo el prefijo `/v1/*` están protegidas por un middleware de seguridad en `app/core/security.py`.
*   **Validación:** Se requiere el header `X-API-KEY`. Si el token es inválido o está ausente, la API responde con un `403 Forbidden`.
*   **Hardening:** Las llaves no están "hardcodeadas"; se cargan desde variables de entorno cifradas en el servidor.

### Validación de Payloads (Anti-Inyección)
*   **Esquemas Pydantic:** Se utiliza tipado estricto para todos los inputs. Si un usuario intenta enviar código malicioso o formatos no permitidos, la API lo rechaza antes de procesarlo (`400 Bad Request`).
*   **Limpieza de Datos:** El servicio `RifInput` limpia automáticamente caracteres especiales, permitiendo solo caracteres alfanuméricos legales.

---

## 2. Seguridad de la Base de Datos y Privacidad

### Aislamiento de Red
*   **Docker Network:** La base de datos PostgreSQL y Redis operan en una red virtual privada de Docker.
*   **Puertos:** El puerto `5432` **no está expuesto** al host ni a internet. Solo la API y n8n pueden comunicarse con la DB internamente.

### Política de Persistencia Temporal (Data Privacy)
*   **TTL (Time-To-Live):** Para cumplir con normativas de privacidad, los datos fiscales extraídos tienen una vida útil de **24 horas**.
*   **Borrado Automático:** Se utiliza un borrado en cascada (`ON DELETE CASCADE`) vinculado a la fecha de creación del lote, garantizando que no quede rastro de información sensible tras su expiración.

---

## 3. Seguridad en Contenedores (Docker)

### Ejecución con Usuarios No Privilegiados
*   **n8n:** El contenedor de n8n ha sido configurado para correr bajo el usuario `node` (UID 1000) en lugar de `root`, limitando el impacto en caso de una vulnerabilidad en la aplicación.
*   **FastAPI:** El `Dockerfile.fastapi` utiliza una imagen base *slim* para reducir la superficie de ataque (eliminando herramientas innecesarias del SO).

### Límites de Recursos
*   **Redis:** Configurado con `maxmemory 256mb` y política `allkeys-lru` para prevenir ataques de agotamiento de memoria (DoS).
*   **n8n:** Limite de memoria de Node.js configurado en 4GB para estabilidad de procesos masivos.

---

## 4. Checklist de Hardening Aplicado (Acceptance Criteria)

| Categoría | Medida de Seguridad | Estado |
| :--- | :--- | :---: |
| **Acceso** | Middleware X-API-KEY operativo | ✅ |
| **Red** | DB y Redis aislados (Sin puertos públicos) | ✅ |
| **Sistema** | Ejecución de n8n como usuario `node` | ✅ |
| **Datos** | Borrado automático de registros (24h) | ✅ |
| **Infra** | Secretos gestionados vía `.env` (No en Git) | ✅ |
| **Carga** | Límite de 2000 registros por lote (Prevención DoS) | ✅ |
| **OCR** | Control de concurrencia (Semáforo asíncrono) | ✅ |

---

## 5. Gestión de Secretos y Configuración
El archivo `.env` es el único punto de configuración de llaves maestras. 
*   **Prohibición:** Está terminantemente prohibido subir el archivo `.env` al repositorio (configurado en `.gitignore`).
*   **Rotación:** Se recomienda cambiar la `SERVER_PASSWORD` y la `FASTAPI_API_KEY` cada 90 días o ante cualquier sospecha de filtración.

---

## 6. Evidencia de Hardening
*   **Prueba de Intrusión Básica:** Al intentar acceder a `http://localhost:8000/v1/consultar/123` sin el header de seguridad, el sistema bloquea la conexión.
*   **Logs de Auditoría:** La API registra intentos de acceso fallidos y errores de validación para monitoreo proactivo.

---

