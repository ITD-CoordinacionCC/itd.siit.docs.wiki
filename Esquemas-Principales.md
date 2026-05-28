Esta sección detalla la estructura lógica de la base de datos PostgreSQL 18. Para facilitar su mantenimiento, escalabilidad y auditoría, la información del Sistema Integral se ha fragmentado en tres esquemas principales.

---

## 🔐 Esquema: Seguridad
Gestiona el control de acceso, la autenticación de los usuarios del sistema y la administración de tokens para las sesiones.

### Tablas Principales
* **`seguridad.usuarios`**: Credenciales encriptadas y estado general de las cuentas.
* **`seguridad.roles`**: Catálogo de niveles de acceso (Administrador, Docente, Alumno).
* **`seguridad.sesiones`**: Registro de tokens de acceso web, fechas de creación y caducidad.

### Arquitectura de Acceso (Falta poner el Original)
```mermaid
erDiagram
    ROLES ||--o{ USUARIOS : "asignado a"
    USUARIOS ||--o{ SESIONES : "genera"
    
    USUARIOS {
        uuid id_usuario PK
        varchar username
        varchar password_hash
        int id_rol FK
    }
    ROLES {
        int id_rol PK
        varchar nombre_rol
    }
    SESIONES {
        uuid id_sesion PK
        uuid id_usuario FK
        varchar token
        timestamp expiracion
    }