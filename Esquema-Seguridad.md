# Esquema: Seguridad

| Detalles del Esquema |
| :--- |
| **Nombre Técnico:** `seguridad` |
| **Propósito:** Control de Accesos y Autenticación |
| **Nivel de Criticidad:** Alto |
| **Depende de:** `alumnos`, `recursos_humanos`, `catalogos` |

## Descripción
Este esquema administra la autenticación, los perfiles de acceso y los privilegios dentro del Sistema Integral de Información. Gestiona desde las credenciales de los usuarios hasta el registro de direcciones IP y sesiones activas, garantizando que cada perfil interactúe exclusivamente con la información autorizada.

## Tablas que lo componen
* **De Autenticación:** `acceso`, `control_accesos`, `correos_institucionales`.
* **De Perfiles:** `tipos_usuarios`, `funciones_sistema`, `funciones_tipos_usuarios`.
* **De Reglas y Privilegios:** `ip_paginas`, `permisos`, `permisos_funciones`, `permisos_grupos`.

---

## 🔗 Relaciones y Dependencias (Foreign Keys)
El esquema de seguridad no opera de manera aislada; requiere vincular las cuentas de acceso con las entidades físicas, académicas y periodos de la institución.

### Dependencias Externas (Hacia otros esquemas)
1. **Con el esquema `alumnos`:**
   * La tabla `control_accesos` se vincula con `alumnos_datos_academicos` para registrar y rastrear la sesión web específica de un estudiante.
2. **Con el esquema `recursos_humanos`:**
   * La tabla `correos_institucionales` está directamente enlazada al ID del empleado en la tabla `personal` para la asignación de cuentas oficiales.
3. **Con el esquema `catalogos`:**
   * Los accesos granulares de las tablas `permisos` y `permisos_grupos` se apoyan en catálogos como `areas`, `carreras` y `periodos_escolares` para delimitar hasta dónde llega la jurisdicción de un administrador o docente (por ejemplo, permitir el cierre de actas solo en un periodo específico).

### Mapa de Relaciones
*(Los diagramas se generan automáticamente leyendo el siguiente bloque de código en GitHub)*

```mermaid
erDiagram
    SEGURIDAD-CONTROL-ACCESOS ||--o| ALUMNOS-DATOS-ACAD : "registra sesión de"
    SEGURIDAD-CORREOS-INST ||--|| RRHH-PERSONAL : "pertenece a"
    SEGURIDAD-PERMISOS }o--|| CATALOGOS-AREAS : "accede a"
    SEGURIDAD-PERMISOS }o--|| CATALOGOS-CARRERAS : "accede a"
    SEGURIDAD-PERMISOS-GRUPOS }o--|| CATALOGOS-PERIODOS : "válidos durante"