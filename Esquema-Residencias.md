# Esquema: Residencias

| Detalles del Esquema |
| :--- |
| **Nombre Técnico:** `residencias` |
| **Propósito:** Gestión de residencias profesionales, vinculación con el sector productivo, seguimiento de proyectos y evaluación |
| **Nivel de Criticidad:** Alto (Requisito indispensable para titulación) |
| **Depende de:** `alumnos`, `recursos_humanos`, `catalogos`, `escolares` |
| **Es dependencia de:** Módulo de etapa final (No tiene dependencias estructurales secundarias) |

## Descripción
El esquema **Residencias** administra el proceso mediante el cual los estudiantes se integran al sector productivo antes de egresar. Controla el catálogo de empresas receptoras, los proyectos propuestos y la asignación crítica de un alumno con sus respectivos asesores (tanto internos como externos). Además, funciona como un gestor de expedientes para rastrear el progreso de las entregas documentales (reportes, actas) hasta la emisión de la calificación final.

## Tablas que lo componen

**Sector Productivo y Proyectos:**
* `res_empresas`: Catálogo de instituciones o empresas donde se desarrollarán las residencias.
* `res_proyectos`: Define el proyecto específico, su folio, y los datos de contacto del asesor externo.

**Asignación y Seguimiento del Alumno:**
* `res_alumno_proyecto`: **Tabla pivote central**. Vincula al estudiante con el proyecto, define quién será su asesor interno y su revisor (docentes), y establece en qué periodo escolar se desarrolla.
* `res_seguimientos`: Bitácora de control documental (fechas de entrega del primer, segundo y tercer seguimiento, anteproyecto, actas de recepción y entrega).
* `res_catalogo_dictamen`: Pequeño catálogo para registrar el veredicto o estado del proyecto.

**Evaluación Final:**
* `res_calificaciones`: Registra la calificación otorgada al alumno, enlazándola directamente con el acta institucional, la materia y el grupo correspondiente de residencias.

---

## 🔗 Relaciones y Dependencias (Foreign Keys)

### Dependencias Externas (Hacia otros esquemas)
1. **Con el esquema `alumnos`:**
   * La tabla pivote `res_alumno_proyecto` requiere obligatoriamente el `id_alumno_academico` para vincular todo el proceso al estudiante.
2. **Con el esquema `recursos_humanos`:**
   * Requiere el `id` de `recursos_humanos.personal` por partida doble: una vez para asignar al **asesor interno** y otra para el **revisor**.
3. **Con los esquemas `catalogos` y `escolares`:**
   * Se apoya en `catalogos.areas` para clasificar los proyectos.
   * Depende de `catalogos.periodos_escolares` para ubicar el proyecto en el tiempo.
   * La tabla `res_calificaciones` exige estar vinculada a una materia de residencias (`catalogos.materias`) y a su respectivo grupo (`escolares.grupos`).

### Mapa de Relaciones Clave

```mermaid
erDiagram
    RES-EMPRESAS ||--o{ RES-PROYECTOS : "propone"
    RES-PROYECTOS ||--o{ RES-ALUMNO-PROYECTO : "asignado a"
    ALUMNOS-DATOS-ACAD ||--o{ RES-ALUMNO-PROYECTO : "cursa"
    RRHH-PERSONAL ||--o{ RES-ALUMNO-PROYECTO : "asesora y revisa"
    
    RES-ALUMNO-PROYECTO ||--o| RES-SEGUIMIENTOS : "tiene entregas en"
    RES-ALUMNO-PROYECTO ||--o| RES-CALIFICACIONES : "obtiene"
    
    RES-CALIFICACIONES }o--|| CATALOGOS-MATERIAS : "pertenece a"
    RES-CALIFICACIONES }o--|| ESCOLARES-GRUPOS : "pertenece a"