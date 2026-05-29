# Esquema: Admisión Aspirantes

| Detalles del Esquema |
| :--- |
| **Nombre Técnico:** `admision_aspirantes` |
| **Propósito:** Gestión de registros de aspirantes, solicitudes de fichas de examen, estudios socioeconómicos preliminares y asignación de aulas de evaluación |
| **Nivel de Criticidad:** Alto (Estacional / Carga masiva) |
| **Depende de:** `catalogos` |
| **Es dependencia de:** El sistema consolida los datos aquí antes de migrarlos al esquema `alumnos` tras la aceptación. |

## Descripción
El esquema **Admisión Aspirantes** controla todo el proceso de captación de nuevos estudiantes. Está diseñado para almacenar de forma exhaustiva el perfil de los egresados de bachillerato que desean ingresar a la institución. Gestiona desde la expedición de la ficha de examen y el control de pagos de derechos, hasta la compleja recopilación de indicadores socioeconómicos requeridos para las estadísticas institucionales y la distribución física de los aspirantes en las aulas el día del examen.

## Tablas que lo componen

**Control de Fichas y Admisión:**
* `fichas_admision`: Almacena el expediente completo del aspirante, incluyendo promedio de bachillerato, escuela de procedencia, datos de contacto y el estado de su proceso administrativo (`estatus_admision`).
* `sol_fichas_aspirantes`: Control riguroso del estado financiero y operativo de la solicitud (número de recibo, fecha de pago y bandera de `aceptado`).
* `sol_ficha_examen`: Registro técnico para el examen de admisión, opciones de carrera solicitadas (Opción 1 y Opción 2), datos de los padres y folios/matrículas correspondientes a **CENEVAL**.

**Estudio Socioeconómico Preliminar:**
* `sol_ficha_ds`: Tabla pivote socioeconómica que centraliza los ingresos familiares, dependientes económicos, características de la vivienda y datos médicos iniciales (tipo de sangre).
* **Tablas de Catálogos Internos (Específicas de Admisión):** `sol_ds_estudios_padres`, `sol_ds_ocupacion_padres`, `sol_ds_quien_vives_actual`, `sol_ds_de_quien_dependes` y `sol_ds_cuartos_personas`.

**Logística del Examen:**
* `aulas_aspirantes`: Organiza la capacidad de los espacios físicos y asigna un rango estricto de fichas (`ficha_inicial` a `ficha_final`) por fecha, hora y carrera para evitar sobrecupos.

---

## 🔗 Relaciones y Dependencias (Foreign Keys)

### Dependencias Externas (Hacia otros esquemas)
1. **Con el esquema `catalogos`:**
   * Las tablas `fichas_admision` y `sol_ficha_examen` dependen masivamente de `catalogos.carreras` para asociar a los aspirantes con las ingenierías o licenciaturas deseadas.
   * `aulas_aspirantes` se conecta directamente con `catalogos.aulas` para validar que los salones utilizados existan en la infraestructura real del instituto.
   * La procedencia escolar y demografía se estandariza mediante `catalogos.escuelas`, `catalogos.tipos_escuelas` y `catalogos.entidades_federativas`.

### Mapa de Relaciones Clave

```mermaid
erDiagram
    CATALOGOS-PERIODOS ||--o{ ADMISION-FICHAS-ADMISION : "rige periodo de"
    CATALOGOS-CARRERAS ||--o{ ADMISION-FICHAS-ADMISION : "solicitada en"
    CATALOGOS-AULAS ||--o{ ADMISION-AULAS-ASPIRANTES : "asigna espacio físico a"
    ADMISION-AULAS-ASPIRANTES ||--o{ ADMISION-SOL-FICHAS-ASP : "distribuye a"
    ADMISION-SOL-FICHAS-ASP ||--|| ADMISION-SOL-FICHA-EXAMEN : "genera"
    ADMISION-SOL-FICHA-EXAMEN ||--o| ADMISION-SOL-FICHA-DS : "evalúa entorno de"