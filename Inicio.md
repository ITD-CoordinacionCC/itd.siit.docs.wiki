# Documentación del Sistema Integral de Información Del Instituto Tecnológico de Durango

> *Este artículo trata sobre la arquitectura de datos del SIE. Para consultar los scripts de migración, ver la sección de [[Migracion]].*

| 📊 Ficha Técnica del Sistema |
| :--- |
| **Motor de BD:** PostgreSQL 18 |
| **Origen:** Sybase ASE 16 |

## Resumen
El **Sistema Integral de Información** es el núcleo de datos diseñado para la modernización académica de la institución. Sustituye al sistema de dos décadas de antigüedad, optimizando la integridad referencial y la seguridad de la información.

## Contenido
1. [Esquemas Principales](#esquemas-principales)
2. [Roles de Acceso](#roles-de-acceso)
3. [Módulos Críticos](#módulos-críticos)

## Esquemas Principales
La base de datos está fragmentada en esquemas lógicos para facilitar el mantenimiento y la auditoría.

* [Esquema Seguridad]:(#esquemas-principales)Control de accesos y tokens.(#esquema-seguridad)
* **Escolares**: Gestión de grupos y horarios.
* **Alumnos**: Expediente académico y datos personales.

---