# Esquema: Catálogos

| Detalles del Esquema |
| :--- |
| **Nombre Técnico:** `catalogos` |
| **Propósito:** Estandarización de datos de referencia, oferta educativa y diccionarios del sistema |
| **Nivel de Criticidad:** Estructural (Columna Vertebral) |
| **Depende de:** `escolares` (solo para validación de planes de estudio) |
| **Es dependencia de:** `alumnos`, `escolares`, `recursos_humanos`, `seguridad`, `admision_aspirantes`, `actividades_extraescolares` |

## Descripción
El esquema **Catálogos** funciona como el diccionario central del sistema. Su objetivo principal es evitar la duplicidad y los errores de captura mediante tablas de referencia (*Lookup Tables*). Aquí se define el "qué", "dónde" y "cuándo" de la institución: desde la geografía y los espacios físicos, hasta la oferta académica (retículas) y el calendario oficial.

## Tablas que lo componen
Para facilitar su comprensión, las tablas se agrupan en las siguientes categorías:

**Estructura del Tiempo Académico:**
* `periodos_escolares`: **La tabla más referenciada del sistema.** Define las fechas de inicio, fin, vacaciones, cortes de evaluación y cierres de selección para cada semestre.

**Oferta Educativa y Retículas:**
* `carreras`, `especialidades` y `nivel_escolar`: Oferta académica disponible.
* `materias` y `tipos_materias`: Catálogo maestro de asignaturas.
* `materias_carreras`: **Tabla pivote crítica**. Define la "retícula" o plan de estudios, enlazando qué materias pertenecen a qué carrera, sus créditos, y horas teóricas/prácticas.

**Infraestructura y Geografía:**
* `edificios` y `aulas`: Control de los espacios físicos y su estatus.
* `entidades_federativas` y `municipios`: Estandarización geográfica para perfiles de alumnos y procedencias.
* `escuelas` y `tipos_escuelas`: Catálogo de escuelas de procedencia (preparatorias, secundarias).

**Estructura Organizacional:**
* `areas` y `nivel_areas`: Departamentos y divisiones de la institución.
* `organigrama` y `puestos`: Jerarquía institucional y catálogo de puestos laborales.

**Tipologías y Clasificaciones:**
* `tipos_documentos`, `tipos_encuestas`, `tipos_evaluacion`, `tipos_equipamientos`, `motivos`, `actividades_apoyo`, `aspectos`, `unidades`.

---

## 🔗 Relaciones y Dependencias (Foreign Keys)

### Dependencias Internas y Externas
Este esquema se relaciona fuertemente consigo mismo para construir jerarquías lógicas (ej. Municipio -> Entidad Federativa, o Materia -> Carrera). Su única dependencia externa notable es hacia `escolares.planes_de_estudio` (desde `tipos_evaluacion`). 

Sin embargo, **es el proveedor principal de llaves foráneas** para el resto del motor de base de datos.

### Mapa de Relaciones Clave

```mermaid
erDiagram
    CATALOGOS-ENTIDADES ||--o{ CATALOGOS-MUNICIPIOS : "contiene"
    CATALOGOS-CARRERAS ||--o{ CATALOGOS-MATERIAS-CARRERAS : "conformada por"
    CATALOGOS-MATERIAS ||--o{ CATALOGOS-MATERIAS-CARRERAS : "asignada a"
    CATALOGOS-EDIFICIOS ||--o{ CATALOGOS-AULAS : "aloja"
    
    %% Relaciones hacia otros esquemas %%
    CATALOGOS-PERIODOS ||--o{ ESCOLARES-GRUPOS : "rige"
    CATALOGOS-PERIODOS ||--o{ ALUMNOS-HISTORIA : "rige"
    CATALOGOS-AREAS ||--o{ RRHH-PERSONAL : "adscribe"