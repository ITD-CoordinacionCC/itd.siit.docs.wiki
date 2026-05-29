# Esquema: Recursos Humanos

| Detalles del Esquema |
| :--- |
| **Nombre Técnico:** `recursos_humanos` |
| **Propósito:** Gestión de personal, plazas, presupuestos, horarios laborales y control de asistencias |
| **Nivel de Criticidad:** Alto |
| **Depende de:** `catalogos`, `escolares` |
| **Es dependencia de:** `seguridad`, `escolares`, `actividades_extraescolares`, `residencias` |

## 📝 Descripción
El esquema **Recursos Humanos** centraliza la administración del personal de la institución. No solo almacena los datos maestros de los empleados (RFC, adscripción), sino que también gestiona la compleja estructura de **plazas y partidas presupuestales** (capítulos financieros), el control de horarios administrativos/docentes, las actividades de apoyo a la docencia y la bitácora operativa de **asistencia a las aulas**.

## Tablas que lo componen

**Estructura del Personal y Puestos:**
* `personal`: Tabla maestra de empleados. Clasifica mediante banderas (*bits*) si un empleado es docente, administrativo o ambos.
* `puestos_personal` y `categorias`: Asignación de puestos específicos, horas asignadas e historial de ratificación.
* `documentos_empleado`: Expediente digitalizado del trabajador.

**Plazas, Finanzas y Presupuesto:**
* `plazas`, `plazas_personal` y `plazas_administrativa`: Control y efectos iniciales/finales de las plazas asignadas.
* `partidas_presupuestales` y `capitulos`: Estructura contable y financiera que sustenta las plazas del personal.
* `centros_trabajos` y `zonas_economicas`: Ubicación laboral y tabuladores salariales correspondientes.

**Horarios y Actividades Operativas:**
* `personal_horario_admon` y `horario_administrativo`: Cronograma detallado de la jornada laboral de lunes a viernes para administrativos.
* `apoyo_docencia` y `personal_horario_apoyo`: Gestión de actividades complementarias a la carga frente a grupo.
* `causa_superavit`: Registro de horas plaza versus horas grupo para control de excedentes.
* `prestamo_maestros`: Movilidad o préstamo de docentes entre diferentes áreas académicas.

**Control de Asistencias:**
* `asis_aula`: Bitácora diaria de asistencia de los profesores a sus respectivos salones de clase.
* `asis_aula_justificada` y `justificacion`: Catálogo de motivos para validar incidencias o inasistencias.

---

## 🔗 Relaciones y Dependencias (Foreign Keys)

### Dependencias Externas (Hacia otros esquemas)
1. **Con el esquema `catalogos`:**
   * La tabla maestra `personal` se asocia con `catalogos.areas` para definir su departamento.
   * Las asistencias (`asis_aula`) validan la integridad del espacio físico mediante `catalogos.aulas`, el tiempo a través de `catalogos.periodos_escolares` y el contenido con `catalogos.materias`.
2. **Con el esquema `escolares`:**
   * La tabla `asis_aula` depende directamente de `escolares.grupos` para asegurar que el docente esté asistiendo al grupo correcto programado para ese semestre.

### Mapa de Relaciones Clave

```mermaid
erDiagram
    CATALOGOS-AREAS ||--o{ RRHH-PERSONAL : "adscribe a"
    RRHH-PERSONAL ||--o{ RRHH-PLAZAS-PERSONAL : "ocupa"
    RRHH-PLAZAS }o--|| RRHH-PARTIDAS-PRESUPUESTALES : "financiada por"
    RRHH-PERSONAL ||--o{ RRHH-ASIS-AULA : "registra entrada de"
    ESCOLARES-GRUPOS ||--o{ RRHH-ASIS-AULA : "pasa lista en"
    CATALOGOS-AULAS ||--o{ RRHH-ASIS-AULA : "sucede en"