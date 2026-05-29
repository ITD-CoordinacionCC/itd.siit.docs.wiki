# Esquema: Migraciones

| Detalles del Esquema |
| :--- |
| **Nombre Técnico:** `migraciones` |
| **Propósito:** Control operativo, paginación y registro de anomalías durante la transición de Sybase a PostgreSQL |
| **Nivel de Criticidad:** Crítico (Exclusivo durante la fase de transición) |
| **Depende de:** Ninguno (Esquema aislado de control) |
| **Es dependencia de:** Ninguno |

## Descripción
El esquema **Migraciones** es una herramienta de ingeniería de software diseñada específicamente para el proceso de transición del motor de base de datos. Permite que los scripts de volcado de datos vía HTTP se ejecuten por lotes (*batches*), rastreando exactamente en qué punto se quedó la transferencia de cada tabla. Además, cuenta con un sistema de auditoría tipo NoSQL (usando campos `jsonb`) para atrapar y registrar cualquier fila que falle al insertarse en el nuevo modelo relacional, evitando que todo el proceso se detenga.

## Tablas que lo componen

**Control de Estado y Paginación:**
* `informacion_migracion`: Tabla maestra para el rastreo del proceso. Guarda el nombre de la tabla que se está migrando, la columna pivote, la cantidad límite por lote (`top`), el punto de reanudación (`offset`) y la marca de tiempo de su `ultimo_uso`.

**Auditoría y Manejo de Errores:**
* `registros_anomalias`: Bitácora de fallos. Utiliza un campo `jsonb` llamado `cosa` para almacenar el *payload* exacto del registro que falló al migrar desde Sybase, junto con un campo `motivo` que explica por qué no cumplió con las nuevas reglas de integridad en Postgres.

---

## 🔗 Relaciones y Dependencias
Dado que este esquema es un "observador" del proceso de volcado de datos, **no tiene relaciones de llave foránea (Foreign Keys)** directas con el resto de los esquemas del sistema. Su aislamiento es intencional para que un fallo de integridad en el negocio (por ejemplo, un alumno sin carrera) no impida que se registre el error en la bitácora.

### Mapa de Flujo Logico

```mermaid
erDiagram
    SYBASE-ASE-16 ||--o{ MIGRACIONES-INFORMACION : "lee offset y límite"
    MIGRACIONES-INFORMACION ||--o{ POSTGRESQL-18 : "inserta datos por lotes"
    POSTGRESQL-18 ||--o{ MIGRACIONES-ANOMALIAS : "devuelve error de FK/Tipo"
    MIGRACIONES-ANOMALIAS ||--o{ PAYLOAD-JSONB : "almacena registro crudo"