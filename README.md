# APLICACIÓN PARA LA GESTIÓN DE MENÚS
Web que actúa como sistema de despliegue de menús de comidas en el comedor de la Fundación Pablo VI 

Este proyecto permite la **gestión semanal de menús de comida y cena** para la Fundación Pablo VI, mediante una interfaz web intuitiva que permite al personal de cocina **insertar**, **visualizar** y próximamente **editar** los menús diarios y semanales.

Se ha priorizado una interfaz clara, moderna y responsive, con un sistema seguro de autenticación de usuarios para proteger la información.

---

## 📌 Funcionalidades principales

- 📝 Formulario para introducir el menú semanal (comidas y cenas).
- 📅 Visualización automática del **menú diario** en función de la hora (comida o cena).
- 📊 Visualización del **menú semanal completo**.
- 🔐 Sistema de **autenticación** con PHP y sesiones.
- 🎨 Diseño personalizado con fondo corporativo y colores de la Fundación Pablo VI.
- 🔁 Sistema preparado para **edición futura** de menús por día.

---

## 🛠️ Tecnologías utilizadas

- **Frontend**: HTML5, CSS3
- **Backend**: PHP
- **Base de Datos**: MySQL (MariaDB)
- **Servidor local**: AppServ
- **Gestor de BD**: phpMyAdmin

---

## 🗂️ Estructura del proyecto

WEB-COMEDOR-FPABLOVI/
│
├── css/
│ └── styles.css
│
├── img/
│ ├── cocina-fondo2.avif
│ └── logo-fundacion.png
│
├── index.php
├── login.php
├── logout.php
├── form-semanal.php
├── menu_semanal.php
├── conexion.php
└── .htaccess (si se requiere protección de rutas)

---

## 🔐 Acceso restringido

Solo los usuarios autenticados pueden acceder a `index.php` y desde ahí navegar al formulario y a la vista de menús.

El archivo `login.php` gestiona las credenciales y crea la sesión correspondiente.  
La sesión se destruye desde `logout.php`.

---

## 🧠 Uso

1. Abrir `http://localhost/WEB-COMEDOR-FPABLOVI/`
2. Iniciar sesión con las credenciales:
   - Usuario: `cocina`
   - Contraseña: `cocinafpvi`
3. Desde el panel principal podrás:
   - Acceder al formulario semanal (`form-semanal.php`)
   - Ver el menú diario o semanal (`menu_semanal.php`)

---

## 🧩 Estructura de la base de datos (`menu_fundacion`)

### Tabla `semanas`
```sql
CREATE TABLE semanas (
  id INT AUTO_INCREMENT PRIMARY KEY,
  anio INT,
  numero_semana INT,
  fecha_inicio DATE,
  fecha_fin DATE
);

### Tabla `dias`
```sql
CREATE TABLE dias (
  id INT AUTO_INCREMENT PRIMARY KEY,
  semana_id INT,
  fecha DATE,
  FOREIGN KEY (semana_id) REFERENCES semanas(id)
);

### Tabla `menus`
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

### Tabla `usuarios`
```sql
CREATE TABLE usuarios (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre_usuario VARCHAR(50) NOT NULL,
  contrasena VARCHAR(255) NOT NULL
);
