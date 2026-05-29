#  Anexos

En esta sección se incluye información complementaria, diagramas, convenciones y recursos adicionales útiles para la administración, desarrollo y mantenimiento de la base de datos del Sistema Integral.

---

## 1. Diagramas Entidad-Relación (DER)

Representación visual de la arquitectura de la base de datos. *(Nota: Sube tus imágenes al repositorio y reemplaza las rutas)*.

* **[Diagrama Completo de Seguridad](./ruta-a-tu-imagen/der_seguridad.png)**: Muestra las relaciones entre usuarios, roles, accesos y permisos.
* **[Diagrama Completo de Alumnos](./ruta-a-tu-imagen/der_alumnos.png)**: Ilustra la conexión entre los datos personales, académicos, socioeconómicos y el historial de calificaciones.
* **[Diagrama Completo de Escolares](./ruta-a-tu-imagen/der_escolares.png)**: Representa la gestión de periodos, grupos, materias y procesos operativos de control escolar.
* **[Diagrama Completo de Recursos Humanos](./ruta-a-tu-imagen/der_recursos_humanos.png)**: Detalla la estructura del personal docente y administrativo, plazas, departamentos y asignaciones.
* **[Diagrama Completo de Actividades Extraescolares](./ruta-a-tu-imagen/der_actividades_extraescolares.png)**: Muestra el registro de créditos complementarios, disciplinas deportivas, culturales y sus participantes.
* **[Diagrama Completo de Auditorías y Servicios](./ruta-a-tu-imagen/der_auditorias_servicios.png)**: Ilustra los registros de logs, bitácoras de cambios en el sistema y evaluaciones.
* **[Diagrama Completo de Admisión de Aspirantes](./ruta-a-tu-imagen/der_admision_aspirantes.png)**: Describe el proceso de nuevo ingreso, solicitud de fichas, registro de exámenes y resultados.
* **[Diagrama Completo de Catálogos](./ruta-a-tu-imagen/der_catalogos.png)**: Agrupa las tablas de referencia general y datos estáticos (estados, municipios, etc.) compartidos por todo el sistema.
* **[Diagrama Completo de Migraciones](./ruta-a-tu-imagen/der_migraciones.png)**: Muestra las tablas temporales y de control utilizadas para la transferencia e importación de datos históricos.
* **[Diagrama Completo de Servicio Social](./ruta-a-tu-imagen/der_servicio_social.png)**: Representa la gestión de dependencias, programas, expedientes, reportes y liberación del servicio.
* **[Diagrama Completo de Residencias](./ruta-a-tu-imagen/der_residencias.png)**: Estructura el control de proyectos, empresas, asesores, revisores y expedientes de residencias profesionales.
* **[Diagrama Completo de Titulaciones](./ruta-a-tu-imagen/der_titulaciones.png)**: Ilustra el flujo de trámites de titulación, opciones, designación de sínodos y actas de examen profesional.

---

## 2. Convenciones de Nomenclatura

Para mantener un estándar limpio y legible en el código SQL y en la estructura de la base de datos, se siguen las siguientes reglas:

* **Tablas y Esquemas:** Uso de *snake_case* en plural y minúsculas (ej. `seguridad.tipos_usuarios`, `alumnos.datos_socioeconomicos`).
* **Claves Primarias (PK):** Nombradas genéricamente como `id` con tipo de dato `bigserial` para auto-incremento.
* **Claves Foráneas (FK):** Prefijo `id_` seguido del nombre de la entidad referenciada (ej. `id_alumno_academico`, `id_tipo_usuario`).
* **Campos Booleanos / Estatus:** Uso de `varchar(1)` o tipos numéricos cortos documentados en el código.

---

## 3. Glosario de Términos Comunes

| Término | Definición |
| :--- | :--- |
| **Token / Session** | Cadena alfanumérica única generada temporalmente para validar que un usuario tiene una sesión activa (ubicado en `seguridad.control_accesos`). |
| **Bytea** | Tipo de dato en PostgreSQL utilizado para almacenar datos binarios (como imágenes de documentos oficiales o firmas). |
| **Kardex / Historial** | Registro acumulado de todas las materias, periodos y calificaciones de un alumno durante su trayectoria académica. |
| **Checksum** | Cadena de validación criptográfica utilizada en las tablas de historial para evitar alteraciones no autorizadas en las calificaciones. |

---

## 4. Scripts y Consultas Útiles

<details>
<summary><b>Limpieza de Sesiones Caducadas (Ejemplo)</b></summary>

```sql
-- Eliminar sesiones que no han tenido actividad reciente (ajustar según reglas de negocio)
DELETE FROM seguridad.control_accesos
WHERE fecha_creacion < NOW() - INTERVAL '24 hours';