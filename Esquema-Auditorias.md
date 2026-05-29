# Esquema: Auditorías de Servicios

| Detalles del Esquema |
| :--- |
| **Nombre Técnico:** `auditorias_servicios` |
| **Propósito:** Evaluación de la calidad de los servicios institucionales mediante encuestas estudiantiles |
| **Nivel de Criticidad:** Media (Métricas de calidad y mejora continua) |
| **Depende de:** `alumnos`, `catalogos` |
| **Es dependencia de:** Ninguno (Esquema de recolección de datos y métricas) |

## Descripción
El esquema **Auditorías de Servicios** está diseñado para gestionar la retroalimentación institucional. Permite al instituto crear encuestas de satisfacción dirigidas a evaluar el desempeño de distintos departamentos (laboratorios, bibliotecas, servicios escolares, etc.). Registra de manera estructurada las preguntas de cada encuesta, así como las evaluaciones, comentarios y el desempeño específico calificado por los estudiantes en un periodo escolar determinado.

## Tablas que lo componen

**Configuración de Encuestas:**
* `as_encuesta`: Define la encuesta en sí, indicando a qué departamento va dirigida y quién es el responsable de dicha área.
* `as_preguntas`: Almacena el banco de preguntas específico (reactivos) vinculado a una encuesta particular.

**Captura de Resultados (Retroalimentación):**
* `as_evaluacion`: Registra el evento general de la evaluación realizada por un alumno, guardando la fecha y sus comentarios o sugerencias abiertas.
* `as_respuestas`: **Tabla transaccional detallada**. Almacena la calificación exacta (`desempeno`) que otorgó un alumno a cada pregunta individual durante un semestre específico.

---

## 🔗 Relaciones y Dependencias (Foreign Keys)

### Dependencias Externas (Hacia otros esquemas)
1. **Con el esquema `alumnos`:**
   * Las tablas transaccionales `as_evaluacion` y `as_respuestas` requieren el `id_alumno_academico` para dar seguimiento a qué estudiante emitió la calificación (y evitar que un mismo alumno evalúe dos veces el mismo servicio en un semestre).
2. **Con el esquema `catalogos`:**
   * La tabla `as_respuestas` depende de `catalogos.periodos_escolares` para encapsular las métricas de calidad. Esto permite comparar el desempeño de los departamentos semestre a semestre.

### Mapa de Relaciones Clave

```mermaid
erDiagram
    AS-ENCUESTA ||--o{ AS-PREGUNTAS : "se compone de"
    AS-ENCUESTA ||--o{ AS-EVALUACION : "es contestada en"
    ALUMNOS-DATOS-ACAD ||--o{ AS-EVALUACION : "realiza"
    
    ALUMNOS-DATOS-ACAD ||--o{ AS-RESPUESTAS : "emite"
    AS-PREGUNTAS ||--o{ AS-RESPUESTAS : "recibe"
    CATALOGOS-PERIODOS ||--o{ AS-RESPUESTAS : "durante"