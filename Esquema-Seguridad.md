Esta sección detalla la estructura lógica de la base de datos PostgreSQL 18. Para facilitar su mantenimiento, escalabilidad y auditoría, la información del Sistema Integral se ha fragmentado en esquemas principales.

---

## 🔐 Esquema: Seguridad

Gestiona el control de acceso, la autenticación de los usuarios del sistema, la administración de tokens para las sesiones y los permisos operativos.

### Tablas Principales

* **`seguridad.tipos_usuarios`**: Catálogo que define los tipos o roles de usuario y sus páginas de inicio.
* **`seguridad.acceso`**: Credenciales de los usuarios, contraseñas, estatus de la cuenta y datos de contacto.
* **`seguridad.control_accesos`**: Registro de tokens de sesión web e IPs conectadas al sistema.
* **`seguridad.correos_institucionales`**: Gestión de correos y contraseñas del personal académico.
* **`seguridad.funciones_sistema`**: Catálogo de los módulos, secciones y funciones disponibles en el sistema.
* **`seguridad.funciones_tipos_usuarios`**: Relación (mapping) que asigna funciones del sistema a roles/tipos de usuario específicos.
* **`seguridad.ip_paginas`**: Restricciones de rangos de IP (inicial y final) permitidas para acceder a ciertas páginas.
* **`seguridad.permisos`**: Asignación de accesos por usuario a áreas y carreras específicas.
* **`seguridad.permisos_funciones`**: Relación directa de permisos especiales a nivel usuario-función.
* **`seguridad.permisos_grupos`**: Control de acceso y fechas límite para el cierre de grupos por usuario y periodo escolar.

<details>
<summary><b>Ver Script SQL (DDL) de Seguridad</b></summary>

```sql
-- =====================================================
-- ESQUEMA: SEGURIDAD (LISTO)
-- =====================================================

CREATE TABLE IF NOT EXISTS seguridad.tipos_usuarios
(
    id bigserial NOT NULL,
    tipo_usuario varchar(3) COLLATE pg_catalog."default" NOT NULL,
    descripcion_tipo varchar(100) COLLATE pg_catalog."default",
    pagina_inicial varchar(100) COLLATE pg_catalog."default",
    CONSTRAINT tipos_usuarios_pkey PRIMARY KEY (id),
    CONSTRAINT tipos_usu4arios_tipo_usuario_key UNIQUE (tipo_usuario)
);

CREATE TABLE IF NOT EXISTS seguridad.acceso
(
    id bigserial NOT NULL,
    usuario varchar(30) COLLATE pg_catalog."default" NOT NULL,
    nombre_usuario varchar(50) COLLATE pg_catalog."default",
    contrasena varchar(100) COLLATE pg_catalog."default" NOT NULL,
    id_tipo_usuario bigint,
    status varchar(1) COLLATE pg_catalog."default",
    correo varchar(100) COLLATE pg_catalog."default",
    telefono varchar(20) COLLATE pg_catalog."default",
    CONSTRAINT acceso_pkey PRIMARY KEY (id),
    CONSTRAINT acceso_usuario_key UNIQUE (usuario)
);

CREATE TABLE IF NOT EXISTS seguridad.control_accesos
(
    id bigserial NOT NULL,
    id_alumno_academico bigint,
    session varchar(64) COLLATE pg_catalog."default",
    ip varchar(16) COLLATE pg_catalog."default",
    CONSTRAINT control_accesos_pkey PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS seguridad.correos_institucionales
(
    id bigserial NOT NULL,
    id_personal_academico bigserial NOT NULL,
    correo varchar(20) COLLATE pg_catalog."default",
    contrasena varchar(100) COLLATE pg_catalog."default",
    CONSTRAINT correos_institucionales_pkey PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS seguridad.funciones_sistema
(
    id bigserial NOT NULL,
    funcion integer NOT NULL,
    seccion varchar(50) COLLATE pg_catalog."default",
    descripcion_funcion varchar(100) COLLATE pg_catalog."default",
    CONSTRAINT funciones_sistema_pkey PRIMARY KEY (id),
    CONSTRAINT funciones_sistema_funcion_key UNIQUE (funcion)
);

CREATE TABLE IF NOT EXISTS seguridad.funciones_tipos_usuarios
(
    id bigserial NOT NULL,
    funcion integer NOT NULL,
    tipo_usuario varchar(3) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT funciones_tipos_usuarios_pkey PRIMARY KEY (id),
    CONSTRAINT funciones_tipos_usuarios_funcion_tipo_usuario_key UNIQUE (funcion, tipo_usuario)
);

CREATE TABLE IF NOT EXISTS seguridad.ip_paginas
(
    id bigserial NOT NULL,
    pagina varchar(100) COLLATE pg_catalog."default" NOT NULL,
    ip_valido_inicial varchar(15) COLLATE pg_catalog."default" NOT NULL,
    ip_valido_final varchar(15) COLLATE pg_catalog."default" NOT NULL,
    descripcion varchar(150) COLLATE pg_catalog."default",
    CONSTRAINT ip_paginas_pkey PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS seguridad.permisos
(
    id bigserial NOT NULL,
    usuario varchar(30) COLLATE pg_catalog."default" NOT NULL,
    id_clave_area bigint,
    id_carrera bigint,
    CONSTRAINT permisos_pkey PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS seguridad.permisos_funciones
(
    id bigserial NOT NULL,
    usuario varchar(30) COLLATE pg_catalog."default" NOT NULL,
    funcion integer NOT NULL,
    CONSTRAINT permisos_funciones_pkey PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS seguridad.permisos_grupos
(
    id bigserial NOT NULL,
    usuario varchar(25) COLLATE pg_catalog."default",
    cierre_grupos varchar(3) COLLATE pg_catalog."default",
    fecha_cierre timestamp without time zone,
    id_periodo_escolar bigint,
    CONSTRAINT permisos_grupos_pkey PRIMARY KEY (id)
);