# Documentación del Sistema Escolar

## 1. Descripción general

El Sistema Escolar es una aplicación web desarrollada con Django y Python, cuyo propósito es facilitar la administración de la información y los procesos relacionados con una institución educativa.

La aplicación permite gestionar diferentes áreas del sistema mediante módulos independientes, organizados para facilitar su mantenimiento y funcionamiento.

## 2. Tecnologías utilizadas

- **Python:** lenguaje de programación utilizado para el desarrollo del sistema.
- **Django:** framework utilizado para desarrollar la aplicación web.
- **SQLite:** sistema de gestión de base de datos.
- **HTML:** estructura de las páginas web.
- **CSS:** diseño y presentación de las interfaces.
- **JavaScript:** funcionalidades e interacciones de la interfaz.
- **Git y GitHub:** control de versiones y almacenamiento del código fuente.

## 3. Estructura del proyecto

El proyecto está organizado mediante aplicaciones de Django. Cada aplicación contiene archivos que permiten gestionar sus funcionalidades de manera independiente.

Entre sus principales módulos se encuentran:

- Alumnos
- Catálogos
- Inicio
- Inscripción
- Tutorías
- Usuarios

## 4. Organización de las aplicaciones

Cada módulo puede contener archivos como:

- `models.py`: define los modelos