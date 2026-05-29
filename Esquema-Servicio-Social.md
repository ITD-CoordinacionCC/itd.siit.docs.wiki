# Esquema: Servicio Social

| Detalles del Esquema |
| :--- |
| **Nombre Técnico:** `servicio_social` |
| **Propósito:** Gestión de dependencias, programas, expedientes y seguimiento del servicio social de los estudiantes |
| **Nivel de Criticidad:** Medio/Alto (Requisito fundamental para titulación) |
| **Depende de:** `alumnos`, `catalogos` |
| **Es dependencia de:** No tiene esquemas que dependan estructuralmente de él (Es un módulo terminal). |

## Descripción
El esquema **Servicio Social** administra uno de los procesos finales más importantes del estudiante. Controla el catálogo de organizaciones (internas y externas) que ofrecen vacantes, los programas de trabajo disponibles y el seguimiento individual de cada alumno. Además, incorpora un micro-módulo de seguridad propio para roles específicos del departamento y gestiona el expediente digital (cartas y seguros) directamente en la base de datos.

## Tablas que lo componen

**Catálogo de Programas y Dependencias:**
* `ss_organizaciones`: Registro de las dependencias, empresas o instituciones receptoras, junto con los datos de sus titulares.
* `ss_tipos_programas`: Clasificación de los programas disponibles.
* `ss_programas`: Tabla central de oferta. Define las fechas, la modalidad (interno/externo), lista de actividades y almacena el plan de trabajo digitalizado.

**Seguimiento y Expediente del Alumno:**
* `ss_seguimiento_alumnos`: Relaciona a un estudiante con un programa específico durante un periodo escolar determinado.
* `ss_documentos_alumnos`: Repositorio digital (`bytea`) del expediente del alumno, almacenando la carta de presentación, compromiso, aceptación y el seguro facultativo.

**Seguridad Interna del Módulo:**
* `ss_roles`, `ss_permisos` y `ss_roles_permisos`: Control de acceso basado en roles (RBAC) exclusivo para la gestión y autorización dentro del departamento de Servicio Social.

---

## 🔗 Relaciones y Dependencias (Foreign Keys)

### Dependencias Externas (Hacia otros esquemas)
1. **Con el esquema `alumnos`:**
   * Tanto el seguimiento (`ss_seguimiento_alumnos`) como el expediente documental (`ss_documentos_alumnos`) requieren obligatoriamente el `id_alumno_academico` para vincular el progreso al historial del estudiante.
2. **Con el esquema `catalogos`:**
   * Depende de `catalogos.periodos_escolares` para registrar en qué semestre el alumno está liberando su servicio social.

### Mapa de Relaciones Clave

```mermaid
erDiagram
    SS-ORGANIZACIONES ||--o{ SS-PROGRAMAS : "ofrece"
    SS-TIPOS-PROGRAMAS ||--o{ SS-PROGRAMAS : "clasifica"
    SS-PROGRAMAS ||--o{ SS-SEGUIMIENTO-ALUMNOS : "es cursado en"
    ALUMNOS-DATOS-ACAD ||--o{ SS-SEGUIMIENTO-ALUMNOS : "realiza"
    CATALOGOS-PERIODOS ||--o{ SS-SEGUIMIENTO-ALUMNOS : "durante"
    SS-PROGRAMAS ||--o{ SS-DOCUMENTOS-ALUMNOS : "respalda"
    ALUMNOS-DATOS-ACAD ||--o{ SS-DOCUMENTOS-ALUMNOS : "entrega expediente"