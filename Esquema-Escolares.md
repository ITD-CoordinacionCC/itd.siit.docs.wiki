# Esquema: Escolares

| Detalles del Esquema |
| :--- |
| **Nombre Técnico:** `escolares` |
| **Propósito:** Gestión transaccional del ciclo escolar, inscripciones y operación académica |
| **Nivel de Criticidad:** Crítico (Operación Diaria) |
| **Depende de:** `catalogos`, `alumnos`, `recursos_humanos` |
| **Es dependencia de:** `recursos_humanos`, `alumnos`, `residencias` |

## 📝 Descripción
El esquema **Escolares** es el motor transaccional del Sistema Integral de Información. Mientras que el esquema `alumnos` guarda el expediente histórico, este esquema maneja el "día a día" de cada periodo escolar: la conformación de grupos, la selección de materias (carga académica), el control de pagos e inscripciones, y el registro de calificaciones parciales.

## Tablas que lo componen
Debido a su magnitud, las tablas se agrupan en las siguientes categorías lógicas:

**Inscripciones y Pagos:**
* `seleccion_materias`: Tabla pivote y la más grande del sistema; registra la carga académica actual del alumno.
* `pagos_inscripciones`, `cuotas`, `descuentos`, `adeudos`: Control financiero y validación de cobros para reinscripción[cite: 2].
* `avisos_reinscripcion` y `autorizaciones_inscripcion`: Reglas de negocio y bloqueos (biblioteca, laboratorios, etc.) para reinscribirse[cite: 2].

**Grupos y Horarios:**
* `grupos`: Define los paralelos, capacidades y maestros asignados a una materia en un periodo[cite: 2].
* `horarios`: Control de días, horas y aulas asignadas[cite: 2].

**Seguimiento Académico (CRT) y Parciales:**
* `crt_calificaciones_parciales`: Registro de evaluaciones intermedias[cite: 2].
* `crt_programa_oficial`, `crt_unidades_tematicas`, `crt_fechas_seguimiento`: Control del avance programático y temarios de los docentes[cite: 2].

**Evaluaciones y Encuestas:**
* `evaluacion_alumnos`, `evaluacion_depto`, `preguntas`: Registro de la evaluación docente institucional al final del periodo[cite: 2].

**Bitácoras Transaccionales:**
* `log_seleccion_materias`, `log_grupos`, `log_bloqueo_inscripcion`: Auditoría de movimientos operativos[cite: 2].

---

## 🔗 Relaciones y Dependencias (Foreign Keys)

### Dependencias Externas (Hacia otros esquemas)
1. **Con el esquema `alumnos`:**
   * Requiere el `id_alumno_academico` para procesar cualquier pago (`pagos_inscripciones`), carga de materias (`seleccion_materias`) o problema en inscripción (`problemas_seleccion`)[cite: 2].
2. **Con el esquema `recursos_humanos`:**
   * Los `grupos` y `horarios` requieren forzosamente el ID del `personal` docente para existir[cite: 2].
3. **Con el esquema `catalogos`:**
   * Prácticamente todas sus tablas dependen fuertemente de `periodos_escolares` y `materias` para organizar la información en el tiempo y el espacio[cite: 2].

### Mapa de Relaciones Clave

```mermaid
erDiagram
    CATALOGOS-PERIODOS ||--o{ ESCOLARES-GRUPOS : "organiza"
    CATALOGOS-MATERIAS ||--o{ ESCOLARES-GRUPOS : "imparte"
    RRHH-PERSONAL ||--o{ ESCOLARES-GRUPOS : "enseña a"
    ESCOLARES-GRUPOS ||--o{ ESCOLARES-SELECCION-MATERIAS : "tiene inscritos a"
    ALUMNOS-DATOS-ACAD ||--o{ ESCOLARES-SELECCION-MATERIAS : "solicita"
    ALUMNOS-DATOS-ACAD ||--o{ ESCOLARES-PAGOS : "paga cuota"