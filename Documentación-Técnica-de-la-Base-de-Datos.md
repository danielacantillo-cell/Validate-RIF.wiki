
---

# Documentación Técnica de la Base de Datos: RIF Validator

## 1. Estrategia de Diseño
El sistema utiliza **PostgreSQL** con una arquitectura relacional diseñada para la alta concurrencia y la integridad de datos. La estructura se divide en tres capas: **Seguridad** (Usuarios), **Orquestación** (Lotes) y **Procesamiento** (Ítems).

### Pilares del Diseño:
*   **Persistencia Temporal:** Los datos sensibles del SENIAT expiran automáticamente a las 24 horas.
*   **Guardado Incremental:** Cada registro se guarda apenas se procesa, evitando pérdida de datos por fallos de red.
*   **Seguridad (Hardening):** La DB está aislada en la red interna de Docker, sin exposición de puertos externos.

---

## 2. Diagrama Entidad-Relación (ERD)
GitHub renderiza este diagrama automáticamente:

```mermaid
erDiagram
    USUARIOS ||--o{ LOTES : gestiona
    LOTES ||--o{ ITEMS_RIF : contiene
    
    USUARIOS {
        int id PK
        string nombre_usuario
        string token_key UK
        boolean activo
    }
    LOTES {
        uuid id_lote PK
        int token_id FK
        int total_records
        string status_lote
        datetime expires_on
        datetime created_at
    }
    ITEMS_RIF {
        uuid id_item PK
        uuid id_lote FK
        string rif_original
        string status_item
        string nombre
        text actividad_economica
        int intentos
        timestamp update_at
    }
```

---

## 3. Diccionario de Datos Detallado

### 3.1 Tabla: `usuarios`
Gestiona el acceso mediante el middleware de la API.
| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | SERIAL (PK) | Identificador único de usuario. |
| `token_key` | VARCHAR(255) | La **X-API-KEY** enviada en los headers (Única y con índice). |
| `activo` | BOOLEAN | Switch de seguridad para deshabilitar accesos. |

### 3.2 Tabla: `lotes` (Orquestación)
Maneja la cabecera del proceso masivo.
| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id_lote` | UUID (PK) | ID único generado para tracking del cliente/n8n. |
| `status_lote` | VARCHAR(20) | `PROCESANDO`, `FINALIZADO`, `ERROR`. |
| `expires_on` | TIMESTAMPTZ | Fecha calculada para el borrado automático (24h). |

### 3.3 Tabla: `items_rif` (Detalle y Resultados)
Almacena la data técnica y los resultados del scraping.
| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id_lote` | UUID (FK) | Relación con el lote (Eliminación en Cascada). |
| `rif_corregido` | VARCHAR(25) | Resultado de la validación matemática (Módulo 11). |
| `status_item` | VARCHAR(20) | `PENDIENTE`, `COMPLETADO`, `ERROR`. |
| `rif_coincide` | BOOLEAN | Indica si el RIF del SENIAT coincide con el solicitado. |
| `error_extraccion` | TEXT | Log detallado en caso de falla de OCR o portal. |

---

## 4. Operaciones Críticas

### A. Persistencia Incremental (DoD)
A diferencia de sistemas que guardan todo al final, este motor utiliza una **conexión asíncrona (`asyncpg`)** para realizar un `UPDATE` en la tabla `items_rif` inmediatamente después de que un ítem es procesado. 
*   **Beneficio:** Si el worker se detiene al 50% de un lote, los resultados procesados ya son consultables.

### B. Limpieza Automática (TTL)
Para cumplir con el hardening y la privacidad, los lotes tienen un tiempo de vida (Time To Live). 
*   **Mecanismo:** La clave foránea en `items_rif` tiene `ON DELETE CASCADE`.
*   **Ejecución:** Un proceso interno elimina los lotes cuya `expires_on < NOW()`, borrando automáticamente miles de ítems asociados de forma eficiente.

### C. Generación de Métricas
El progreso del lote se calcula dinámicamente mediante una consulta agregada:
```sql
SELECT status_item, COUNT(*) 
FROM items_rif 
WHERE id_lote = 'uuid-del-lote' 
GROUP BY status_item;
```

---

## 5. Backup y Hardening de la Base de Datos

### Seguridad (Hardening Checklist):
1.  **Aislamiento:** El puerto `5432` solo es accesible por el servicio `fastapi-app` y `n8n` dentro del bridge de Docker.
2.  **Credenciales:** Contraseña robusta gestionada por la variable `${SERVER_PASSWORD}`.
3.  **Privilegios:** El usuario de la app solo tiene permisos sobre las tablas del esquema `public`.

### Runbook de Backup (DoD):
*   **Backup:** El sistema realiza un volcado de datos diario. En Windows se puede forzar con la opción 5 del archivo `gestionar_n8n.bat`.
*   **Restore:** 
    1. Asegurar que el contenedor de DB esté detenido.
    2. Copiar el contenido de la carpeta de backup a `./postgres_data`.
    3. Reiniciar: `docker-compose up -d db`.

---

## 6. Inicialización (SQL DDL)
Este código es el que garantiza la estructura correcta en el primer despliegue:

```sql
-- Estructura de tablas optimizada con índices
CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    nombre_usuario VARCHAR(100) NOT NULL,
    token_key VARCHAR(255) UNIQUE NOT NULL,
    activo BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE lotes (
    id_lote UUID PRIMARY KEY,
    token_id INTEGER REFERENCES usuarios(id),
    total_records INTEGER NOT NULL,
    status_lote VARCHAR(20) DEFAULT 'PROCESANDO',
    expires_on TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE items_rif (
    id_item UUID PRIMARY KEY,
    id_lote UUID REFERENCES lotes(id_lote) ON DELETE CASCADE,
    rif_original VARCHAR(50),
    status_item VARCHAR(20) DEFAULT 'PENDIENTE',
    nombre TEXT,
    actividad_economica TEXT,
    update_at TIMESTAMPTZ DEFAULT NOW(),
    -- Índices para búsquedas masivas rápidas
    CONSTRAINT idx_item_batch UNIQUE (id_lote, rif_original)
);

CREATE INDEX idx_lotes_expiracion ON lotes(expires_on);
```

---
