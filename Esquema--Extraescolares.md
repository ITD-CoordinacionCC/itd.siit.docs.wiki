# Esquema: Actividades Extraescolares

| Detalles del Esquema |
| :--- |
| **Nombre Técnico:** `actividades_extraescolares` |
| **Propósito:** Gestión de la oferta cultural, deportiva y cívica, así como el historial de acreditación de créditos complementarios |
| **Nivel de Criticidad:** Medio (Requisito para liberación de actividades de formación integral) |
| **Depende de:** `alumnos`, `recursos_humanos`, `catalogos` |
| **Es dependencia de:** Ninguno (Es un esquema de acreditación paralela) |

## Descripción
El esquema **Actividades Extraescolares** administra la oferta de clubes, disciplinas deportivas y talleres culturales de la institución. Gestiona sus propios espacios físicos (canchas, talleres) y delega roles a promotores (personal encargado). Almacena tanto la inscripción vigente de los estudiantes en los grupos extraescolares como el registro histórico de sus resultados (acreditado/no acreditado) por semestre.

## Tablas que lo componen

**Catálogo de Disciplinas y Espacios:**
* `extra_actividades`: El catálogo maestro de las disciplinas ofrecidas (ej. Fútbol, Danza, Escolta).
* `extra_tipos_actividades`: Clasificación general de las actividades (Cultural, Deportiva, Cívica).
* `extra_lugares`: Inventario de instalaciones físicas (canchas, gimnasios, auditorios) junto con su capacidad máxima.

**Gestión de Grupos y Personal:**
* `extra_grupos`: Tabla pivote de la oferta. Define qué actividad se imparte, en qué lugar, el horario, y quién es el promotor asignado en un periodo específico.
* `extra_tipos_usuarios`: Relaciona a un empleado docente/administrativo con el rol de promotor o encargado de una disciplina.
* `extraescolares_periodo`: Bandera de configuración general para la activación del módulo en el semestre actual.

**Inscripción e Historial del Alumno:**
* `extra_inscritos`: Registro de los alumnos que actualmente cursan una actividad en el periodo activo.
* `extra_historia_actividades`: Bitácora inmutable (kárdex extraescolar) que almacena el resultado final obtenido por el alumno al concluir el semestre.

---

## 🔗 Relaciones y Dependencias (Foreign Keys)

### Dependencias Externas (Hacia otros esquemas)
1. **Con el esquema `alumnos`:**
   * Las tablas `extra_inscritos` y `extra_historia_actividades` requieren obligatoriamente el `id_alumno_academico` para asociar los créditos complementarios al expediente correcto.
2. **Con el esquema `recursos_humanos`:**
   * La tabla `extra_tipos_usuarios` se enlaza con el ID de `personal` para otorgar los accesos y registrar quién imparte el grupo.
3. **Con el esquema `catalogos`:**
   * La oferta de grupos (`extra_grupos`) y el registro histórico (`extra_historia_actividades`) dependen de `catalogos.periodos_escolares` para ubicar las actividades en el calendario.

### Mapa de Relaciones Clave

```mermaid
erDiagram
    EXTRA-ACTIVIDADES ||--o{ EXTRA-GRUPOS : "se imparte en"
    EXTRA-LUGARES ||--o{ EXTRA-GRUPOS : "aloja a"
    RRHH-PERSONAL ||--o{ EXTRA-TIPOS-USUARIOS : "fungirá como"
    EXTRA-TIPOS-USUARIOS ||--o{ EXTRA-GRUPOS : "es promotor de"
    
    ALUMNOS-DATOS-ACAD ||--o{ EXTRA-INSCRITOS : "selecciona"
    EXTRA-GRUPOS ||--o{ EXTRA-INSCRITOS : "tiene lista de"
    
    CATALOGOS-PERIODOS ||--o{ EXTRA-HISTORIA : "registrada durante"
    ALUMNOS-DATOS-ACAD ||--o{ EXTRA-HISTORIA : "obtiene resultado en"