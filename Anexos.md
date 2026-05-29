#  Anexos

En esta sección se incluye información complementaria, diagramas, convenciones y recursos adicionales útiles para la administración, desarrollo y mantenimiento de la base de datos del Sistema Integral.

---

## 1. Diagramas Entidad-Relación (DER)

Representación visual de la arquitectura de la base de datos. *(Nota: Sube tus imágenes al repositorio y reemplaza las rutas)*.

* **[Diagrama Completo de Seguridad](./ruta-a-tu-imagen/der_seguridad.png)**: Muestra las relaciones entre usuarios, roles, accesos y permisos.
* **[Diagrama Completo de Alumnos](./ruta-a-tu-imagen/der_alumnos.png)**: Ilustra la conexión entre los datos personales, académicos, socioeconómicos y el historial de calificaciones.
* **[Diagrama Completo de escolares](./ruta-a-tu-imagen/der_seguridad.png)**
* **[Diagrama Completo de recursos_humanos](./ruta-a-tu-imagen/der_seguridad.png)**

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