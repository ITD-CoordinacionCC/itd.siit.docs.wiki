# Esquema: Titulaciones

| Detalles del Esquema |
| :--- |
| **Nombre Técnico:** `titulaciones` |
| **Propósito:** Gestión de modalidades de egreso, asignación de jurados, control de actas y expedición de títulos |
| **Nivel de Criticidad:** Alto (Emisión de documentos oficiales) |
| **Depende de:** `alumnos`, `catalogos` |
| **Es dependencia de:** Ninguno (Es un esquema de conclusión terminal) |

## Descripción
El esquema **Titulaciones** administra la etapa final de la trayectoria de un estudiante. Se encarga de documentar bajo qué modalidad se titula el egresado, quiénes conforman su jurado evaluador (presidente, secretario, vocal y suplente), y en qué fecha se realiza su protocolo. Además, es el repositorio oficial de los metadatos del título físico, almacenando el número de libro, foja, acta y la cédula profesional.

## Tablas que lo componen

**Catálogos Internos de Modalidades:**
* `opciones_titulacion` y `tit_opciones`: Definen las diferentes vías por las cuales un alumno puede titularse (ej. Tesis, CENEVAL, Promedio, Proyecto de Residencia).
* `tit_horas`: Catálogo auxiliar para estandarizar los horarios de los protocolos de titulación.

**Proceso y Seguimiento:**
* `titulaciones`: **Tabla principal del esquema**. Almacena la solicitud formal, el jurado asignado, la fecha de examen, y los folios oficiales del documento emitido (libro, acta, foja, cédula profesional).
* `tit_proceso_tit`: Bitácora que rastrea en qué "paso" o etapa del trámite de titulación se encuentra el alumno.

**Históricos e Ingresos:**
* `tit_historia`: Respaldo histórico de los protocolos de titulación realizados.
* `tit_nuevos_tit`: Registro de los aspirantes de nuevo ingreso al proceso de titulación (transición de egresado a titulado).

---

## 🔗 Relaciones y Dependencias (Foreign Keys)

### Dependencias Externas (Hacia otros esquemas)
1. **Con el esquema `alumnos`:**
   * Es la dependencia más fuerte. Las tablas `titulaciones`, `tit_historia`, `tit_nuevos_tit` y `tit_proceso_tit` están ancladas obligatoriamente al `id_alumno_academico`. No puede existir un proceso de titulación sin un expediente académico consolidado.
2. **Con el esquema `catalogos`:**
   * Se relaciona con `catalogos.periodos_escolares` a través de la tabla principal `titulaciones` para registrar estadísticamente en qué semestre se cerró el proceso de egreso.

### Mapa de Relaciones Clave

```mermaid
erDiagram
    TITULACIONES-OPCIONES ||--o{ TITULACIONES : "define modalidad de"
    ALUMNOS-DATOS-ACAD ||--o{ TITULACIONES : "solicita"
    CATALOGOS-PERIODOS ||--o{ TITULACIONES : "registrada en"
    
    ALUMNOS-DATOS-ACAD ||--o{ TIT-PROCESO-TIT : "avanza trámite en"
    ALUMNOS-DATOS-ACAD ||--o{ TIT-HISTORIA : "respalda acta de"