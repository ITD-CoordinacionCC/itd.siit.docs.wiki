# Esquema: Alumnos

| 🎓 Detalles del Esquema |
| :--- |
| **Nombre Técnico:** `alumnos` |
| **Propósito:** Gestión integral del expediente y trayectoria del estudiante |
| **Nivel de Criticidad:** Crítico (Núcleo del Sistema) |
| **Depende de:** `catalogos`, `escolares` |
| **Es dependencia de:** `servicio_social`, `residencias`, `titulaciones`, `escolares` |

## 📝 Descripción
Este esquema es el corazón del Sistema Integral de Información. Administra todo el ciclo de vida del estudiante desde que formaliza su inscripción hasta que egresa. Separa estratégicamente la identidad legal del alumno de su estatus académico, permitiendo un seguimiento preciso de sus calificaciones, historial, situación socioeconómica y equivalencias.

## 🗃️ Tablas que lo componen

**Datos Maestros y Personales:**
* `alumnos_datos_personales`: Identidad legal, CURP, NSS y contacto.
* `alumnos_datos_academicos`: Estatus actual, semestre, número de control y promedios. Pivote principal del esquema.
* `alumnos_generales` y `datos_socioeconomicos`: Demografía, información familiar, laboral y económica.

**Historial y Calificaciones:**
* `historia_alumno`: Registro granular de calificaciones por materia, periodo y tipo de evaluación.
* `historia_alumno_bitacora`: Auditoría de cambios y movimientos en las calificaciones.
* `historia_alumno_egresado`: Consolidación inmutable de materias acreditadas para proceso de titulación.
* `acumulado_historico`: Resumen de créditos y promedios calculados por periodo.

**Documentación y Antecedentes:**
* `documentos_alumnos`: Expediente digital (archivos físicos digitalizados).
* `alumnos_datos_escuelas_procedencia` y `alumnos_equivalencias`: Antecedentes académicos y revalidación de materias.

---

## 🔗 Relaciones y Dependencias (Foreign Keys)
Dado que es un esquema central, `alumnos` interactúa fuertemente con la oferta educativa y la programación académica.

### Dependencias Externas (Hacia otros esquemas)
1. **Con el esquema `catalogos`:**
   * Depende masivamente de catálogos para estandarizar información: `carreras`, `especialidades`, `nivel_escolar`, `materias`, `tipos_evaluacion`, `entidades_federativas` y `periodos_escolares`.
2. **Con el esquema `escolares`:**
   * La tabla `historia_alumno` se enlaza con `escolares.grupos` y `escolares.planes_de_estudio` para validar exactamente en qué grupo y bajo qué retícula aprobó una asignatura.

### 📊 Mapa de Relaciones Clave

```mermaid
erDiagram
    ALUMNOS-DATOS-PERSONALES ||--o| ALUMNOS-DATOS-ACAD : "identifica a"
    ALUMNOS-DATOS-ACAD }o--|| CATALOGOS-CARRERAS : "inscrito en"
    ALUMNOS-DATOS-ACAD ||--o{ HISTORIA-ALUMNO : "cursa"
    HISTORIA-ALUMNO }o--|| ESCOLARES-GRUPOS : "pertenece a"
    HISTORIA-ALUMNO }o--|| CATALOGOS-PERIODOS : "evaluado en"
    HISTORIA-ALUMNO }o--|| CATALOGOS-MATERIAS : "calificación de"