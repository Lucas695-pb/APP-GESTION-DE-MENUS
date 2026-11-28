# WEB PHP DE MENÚS

### Sistema de gestión de menús para el comedor de la Fundación Pablo VI

Aplicación web desarrollada en **PHP y MySQL** que permite gestionar y visualizar los menús semanales de comida y cena del comedor de la Fundación Pablo VI.

El proyecto tiene como objetivo facilitar la organización de los menús mediante una interfaz sencilla, intuitiva y adaptable a diferentes dispositivos.

La aplicación incorpora un sistema de autenticación mediante sesiones PHP para restringir el acceso a las funcionalidades de gestión.

---

## Funcionalidades principales

- **Gestión semanal:** formulario para introducir los menús de comida y cena.
- **Menú diario:** visualización automática del menú correspondiente según la hora del día.
- **Menú semanal:** consulta de los menús programados para toda la semana.
- **Autenticación:** control de acceso mediante PHP y sesiones.
- **Diseño responsive:** interfaz adaptable a diferentes dispositivos.
- **Personalización:** diseño basado en la identidad visual de la Fundación Pablo VI.

### Funcionalidades previstas

- Edición de menús previamente registrados.
- Mejoras en la administración y organización de los menús.

---

## Tecnologías utilizadas

| Componente | Tecnología |
|---|---|
| Frontend | HTML5, CSS3 |
| Backend | PHP |
| Base de datos | MySQL / MariaDB |
| Servidor de desarrollo | AppServ |
| Administración de BD | phpMyAdmin |
| Autenticación | Sesiones PHP |

---

## Estructura del proyecto

```text
WEB-COMEDOR-FPABLOVI/
│
├── css/
│   └── styles.css
│
├── img/
│   ├── cocina-fondo2.avif
│   └── logo-fundacion.png
│
├── index.php
├── login.php
├── logout.php
├── form-semanal.php
├── menu_semanal.php
├── conexion.php
└── .htaccess (opcional)
```

### Descripción de los archivos

| Archivo | Función |
|---|---|
| `index.php` | Página principal de la aplicación. |
| `login.php` | Gestión del inicio de sesión. |
| `logout.php` | Cierre de sesión del usuario. |
| `form-semanal.php` | Introducción de menús semanales. |
| `menu_semanal.php` | Visualización de menús diarios y semanales. |
| `conexion.php` | Conexión con la base de datos. |
| `styles.css` | Estilos de la interfaz web. |

---

## Autenticación y acceso

La aplicación cuenta con un sistema de autenticación basado en **PHP y sesiones**.

El acceso a las funcionalidades de gestión está reservado a usuarios autorizados.

- `login.php` gestiona el inicio de sesión.
- `index.php` funciona como panel principal.
- `logout.php` permite finalizar la sesión.

Por motivos de seguridad, las credenciales de acceso y los datos sensibles de configuración no se incluyen en esta documentación.

---

## Entorno de desarrollo

El proyecto se ha desarrollado para ejecutarse en un entorno local utilizando **AppServ, PHP y MySQL**.

### Requisitos

- Servidor web compatible con PHP.
- MySQL o MariaDB.
- Navegador web actualizado.
- Herramienta de administración de bases de datos, como phpMyAdmin (opcional).

### Ejecución local

1. Configurar un servidor web con soporte para PHP.
2. Colocar los archivos del proyecto en el directorio correspondiente del servidor.
3. Crear la base de datos y sus tablas.
4. Configurar la conexión con la base de datos mediante un mecanismo seguro, sin publicar credenciales.
5. Acceder a la aplicación desde el navegador:

`http://localhost/WEB-COMEDOR-FPABLOVI/`

6. Iniciar sesión con una cuenta autorizada.

**Nota:** las credenciales y los parámetros privados de conexión deben configurarse de manera independiente y mantenerse fuera del control de versiones.

---

## Estructura de la base de datos

La aplicación utiliza una base de datos relacional denominada `menu_fundacion`, organizada en cuatro tablas principales.

### Tabla `semanas`

Almacena la información correspondiente a las semanas registradas.

```sql
CREATE TABLE semanas (
    id INT AUTO_INCREMENT PRIMARY KEY,
    anio INT,
    numero_semana INT,
    fecha_inicio DATE,
    fecha_fin DATE
);
```

### Tabla `dias`

Relaciona cada día con la semana correspondiente.

```sql
CREATE TABLE dias (
    id INT AUTO_INCREMENT PRIMARY KEY,
    semana_id INT,
    fecha DATE,
    FOREIGN KEY (semana_id) REFERENCES semanas(id)
);
```

### Tabla `menus`

Contiene los menús de comida y cena asociados a cada día.

```sql
CREATE TABLE menus (
    id INT AUTO_INCREMENT PRIMARY KEY,
    dia_id INT,
    tipo ENUM('comida', 'cena'),
    comida_primero TEXT,
    comida_segundo TEXT,
    comida_postre TEXT,
    cena_primero TEXT,
    cena_segundo TEXT,
    cena_postre TEXT,
    fecha DATE,
    FOREIGN KEY (dia_id) REFERENCES dias(id)
);
```

### Tabla `usuarios`

Almacena la información necesaria para identificar a los usuarios de la aplicación.

```sql
CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre_usuario VARCHAR(50) NOT NULL,
    contrasena VARCHAR(255) NOT NULL
);
```

---

## Objetivos del proyecto

Este desarrollo permite poner en práctica diferentes conocimientos relacionados con la programación y el desarrollo web:

- Desarrollo de aplicaciones dinámicas con PHP.
- Diseño y gestión de bases de datos relacionales.
- Comunicación entre el servidor y MySQL.
- Implementación de sistemas de autenticación.
- Organización de proyectos web.
- Diseño de interfaces adaptables a distintos dispositivos.

---

## Estado del proyecto

**Versión inicial desarrollada.**

La aplicación dispone de las funcionalidades principales para introducir y visualizar menús semanales.

Se contemplan futuras mejoras relacionadas con la edición de menús y la administración del sistema.

---

## Autor

**Lucas Parreño**

Proyecto de desarrollo web con PHP y MySQL.

GitHub: [Lucas695-pb](https://github.com/Lucas695-pb)
