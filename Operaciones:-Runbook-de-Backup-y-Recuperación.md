
---

# Operaciones: Runbook de Backup y Recuperación

Este documento describe los procedimientos para realizar copias de seguridad (Backups) y restaurar la base de datos (Restore) del sistema RIF Validator.

## 1. Frecuencia de Backups
Se recomienda realizar backups diarios para garantizar la integridad de los datos en caso de fallos inesperados.

## 2. Tipos de Backups

*   **Backup Completo (Full Backup):** Incluye la base de datos PostgreSQL, la configuración de n8n y los flujos de automatización.
*   **Backup en Caliente (Hot Backup):** Se realiza con los servicios en ejecución, minimizando el tiempo de inactividad.

## 3. Procedimiento de Backup (Manual)
Este método se ejecuta mediante el script `gestionar_n8n.bat` (solo en Windows).

1.  **Abrir la consola:** Ejecuta `gestionar_n8n.bat` como administrador.
2.  **Seleccionar Opción:** Elige la opción `5: CREAR BACKUP TOTAL`.
3.  **Verificar:** El script mostrará un mensaje de confirmación y la ubicación del backup.

**Ubicación del Backup:** `backups/backup_AAAA-MM-DD_HH-MM` (ej: `backups/backup_2026-03-06_14-30`).

**Contenido del Backup:**
*   Carpeta `postgres_data`: Contiene los archivos de datos de PostgreSQL.
*   Carpeta `n8n_data`: Almacena la configuración y los flujos de n8n.
*   Archivo `.env`: Variables de entorno con claves y contraseñas.

## 4. Procedimiento de Restauración (Paso a Paso)

### Pre-requisitos:
*   Acceso al servidor donde se ejecuta el sistema.
*   Archivo de backup válido (carpeta `backup_AAAA-MM-DD_HH-MM`).

### Pasos:
1.  **Detener los Servicios:**
    ```bash
    docker-compose down
    ```
2.  **Copiar Datos del Backup:** Sustituye las carpetas existentes con las del backup.
    *   Copiar el contenido de `backup_AAAA-MM-DD_HH-MM/postgres_data` a `./postgres_data`.
    *   Copiar el contenido de `backup_AAAA-MM-DD_HH-MM/n8n_data` a `./n8n_data`.
3.  **Verificar Permisos:** Asegúrate de que las carpetas tengan los permisos correctos para el usuario `postgres` y `node`.
4.  **Iniciar los Servicios:**
    ```bash
    docker-compose up -d
    ```

## 5. Verificación Post-Restauración
1.  **Acceder a la API:** Abre `http://localhost:8000/v1/health` y verifica que responda con status "ok".
2.  **Acceder a n8n:** Abre `http://localhost:5678` y verifica que los flujos estén presentes.
3.  **Consultar la Base de Datos:** Ejecuta una consulta simple en la tabla `usuarios` para verificar la integridad de los datos.

## 6. Hardening y Consideraciones de Seguridad
*   **Almacenamiento Seguro:** Los archivos de backup deben almacenarse en un lugar seguro, preferiblemente cifrados.
*   **Acceso Restringido:** Limitar el acceso a los archivos de backup solo a personal autorizado.
*   **Rotación de Backups:** Implementar una política de rotación para evitar la acumulación excesiva de backups.

## 7. Evidencia de Pruebas de Restauración
| Fecha de Prueba | Responsable | Resultado | Observaciones |
| :--- | :--- | :--- | :--- |
| 2026-03-06 | Daniela Cantillo | Éxito | Se verificó la integridad de los datos y el correcto funcionamiento de la API y n8n. |

---

Este Runbook proporciona una guía clara y concisa para realizar backups y restauraciones. Recuerda actualizar este documento con cualquier cambio en la infraestructura o configuración del sistema.