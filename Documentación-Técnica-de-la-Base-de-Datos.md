
# 🗄️<img width="2212" height="1649" alt="Diagrama DB Validate RIF" src="https://github.com/user-attachments/assets/2a77aa79-72d1-48bc-9291-8076ef09acdc" />

El sistema utiliza una arquitectura de base de datos relacional para gestionar la seguridad, la persistencia temporal de los datos fiscales (24 horas) y el seguimiento de lotes masivos de hasta 2000 registros.
La base de datos debe contar con una estructura que permita búsquedas rápidas por ID y una limpieza automática eficiente.

Para la consulta de los datos del sistema, se va a manejar por identificadores de lote, es decir, sin importar la cantidad de registros, tanto como para solicitudes únicas como para solicitudes masivas, de esta manera se garantiza que al hacer una consulta el usuario tenga que hacerla registro por registro sino que consulta el lote completo que envió para procesar. 


* **Motor de Base de Datos:** PostgreSQL
* **Nombre de la Base de Datos:** `rif_validator_db`

---

## 1. Diagrama Entidad-Relación (ERD)

La estructura se basa en una jerarquía de tres niveles: **Seguridad (Usuarios/Access Token) > Lote (Cabecera) > Ítem (Detalle)**.

```mermaid
erDiagram
    USUARIOS ||--o{ LOTES : "autoriza"
    LOTES ||--o{ ITEMS_RIFS : "contiene"

    USUARIOS {
        int id PK
        string nombre_usuario
        string token_key UK
        boolean activo
        timestamp created_at
    }

    LOTES {
        uuid id_lote PK
        int token_id FK
        int total_records
        string status_lote "PROCESANDO, FINALIZADO"
        timestamp created_at
    }

    ITEMS_RIFS {
        uuid id_item PK
        uuid id_lote FK
        string rif_original "Con guión"
        string rif_limpio "Sin guión"
        string global_id "ID Cliente"
        string rif_corregido
        string v_error_antes_tipo
        string v_error_antes_det
        string status_item "PENDIENTE, COMPLETADO, ERROR"
        string nombre
        string actividad_economica
        string error_extraccion
        int intentos
        timestamp update_at
    }
```

---

## 2. Diccionario de Datos

### 2.1 Tabla: `usuarios` (Persistencia Permanente)
Almacena las credenciales de acceso para los usuarios de la API.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | SERIAL | PRIMARY KEY | Identificador interno único. |
| `nombre_usuario` | VARCHAR | NOT NULL | Nombre de la empresa o usuario. |
| `token_key` | VARCHAR | UNIQUE, NOT NULL | X-API-KEY necesaria en los headers. |
| `activo` | BOOLEAN | DEFAULT TRUE | Estado del acceso (Permitido/Denegado). |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | Fecha de registro del usuario. |

### 2.2 Tabla: `lotes` (Persistencia 24 Horas)
Agrupa las solicitudes de validación o extracción masiva.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id_lote` | UUID | PRIMARY KEY | Identificador único para consulta del cliente. |
| `token_id` | INTEGER | FK (usuarios) | ID del usuario que realizó la carga. |
| `total_records` | INTEGER | NOT NULL | Cantidad de RIFs contenidos en el lote. |
| `status_lote` | VARCHAR | DEFAULT 'PROCESANDO'| Estado global: PROCESANDO o FINALIZADO. |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | Inicio del tiempo de vida (expira en 24h). |

### 2.3 Tabla: `items_rif` (Persistencia 24 Horas)
Contiene la data técnica de validación y los resultados obtenidos del SENIAT.

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id_item` | UUID | PRIMARY KEY interno. |
| `id_lote` | UUID | FK (lotes) **ON DELETE CASCADE**. |
| `rif_original` | VARCHAR | RIF tal cual fue recibido (ej: V-12345678-9). |
| `rif_limpio` | VARCHAR | RIF normalizado para el portal (ej: V123456789). |
| `global_id` | VARCHAR | Identificador de seguimiento enviado por el usuario. |
| `rif_corregido` | VARCHAR | RIF generado tras la validación matemática. |
| `status_item` | VARCHAR | PENDIENTE, PROCESANDO, COMPLETADO, ERROR. |
| `nombre` | TEXT | Razón Social oficial devuelta por el SENIAT. |
| `actividad_economica`| TEXT | Actividad económica registrada del contribuyente. |
| `error_seniat` | TEXT | Detalle de falla (Captcha incorrecto, Inexistente, etc). |
| `intentos` | INTEGER | Contador de intentos de resolución OCR (Límite: 5). |

---

## 3. Lógica de Persistencia y Limpieza

Para garantizar el cumplimiento de la política de almacenamiento de **1 día**, se implementa un mecanismo de **Borrado en Cascada**.

*   **Regla de Negocio:** Ningún dato fiscal (`items_rif`) debe persistir más de 24 horas después de la creación del lote.
*   **Mecanismo:** La tabla `items_rif` está vinculada a `lotes` mediante una clave foránea con la propiedad `ON DELETE CASCADE`.
*   **Proceso Automatizado (Cron Job):**
    ```sql
    DELETE FROM lotes WHERE created_at < NOW() - INTERVAL '24 hours';
    ```
    Al ejecutar esta sentencia, la base de datos elimina automáticamente todos los registros hijos en `items_rif` asociados a los lotes expirados.

---

## 4. SQL de Inicialización (DDL)

```sql
-- 1. Tabla de Seguridad (Usuarios)
CREATE TABLE usuarios (
  id SERIAL PRIMARY KEY,
  nombre_usuario VARCHAR(100) NOT NULL,
  token_key VARCHAR(255) UNIQUE NOT NULL,
  activo BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 2. Tabla de Cabecera (Lotes)
CREATE TABLE lotes (
  id_lote UUID PRIMARY KEY,
  token_id INTEGER REFERENCES usuarios(id),
  total_records INTEGER NOT NULL,
  status_lote VARCHAR(20) DEFAULT 'PROCESANDO',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 3. Tabla de Detalle (Items RIF)
CREATE TABLE items_rif (
  id_item UUID PRIMARY KEY,
  id_lote UUID REFERENCES lotes(id_lote) ON DELETE CASCADE,
  rif_original VARCHAR(50),
  rif_limpio VARCHAR(20),
  global_id VARCHAR(100),
  rif_corregido VARCHAR(25),
  v_error_antes_tipo TEXT,
  v_error_antes_det TEXT,
  v_error_despues_tipo TEXT,
  v_error_despues_det TEXT,
  captcha VARCHAR(20),
  rif_parsed VARCHAR(25),
  nombre TEXT,
  firma_personal TEXT,
  actividad_economica TEXT,
  condicion TEXT,
  error_extraccion TEXT,
  intentos INTEGER DEFAULT 0,
  rif_coincide BOOLEAN,
  status_item VARCHAR(20) DEFAULT 'PENDIENTE',
  update_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 4. Índices de Optimización
CREATE INDEX idx_lotes_fecha ON lotes(created_at);
CREATE INDEX idx_items_lote ON items_rif(id_lote);
```