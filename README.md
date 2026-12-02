# Sistema Escolar

## 1. Descripción del proyecto

Sistema Escolar es una aplicación web desarrollada con Django y Python, cuyo propósito es facilitar la administración y organización de la información de una institución educativa.

El sistema integra diferentes módulos que permiten gestionar información académica, consultar catálogos escolares y acceder a distintas secciones relacionadas con los procesos administrativos y educativos.

El proyecto busca ofrecer una estructura organizada, sencilla de utilizar y que permita centralizar las principales funciones de gestión escolar.

## 2. Objetivo general

Desarrollar una aplicación web para la gestión de información escolar mediante el uso del framework Django, implementando diferentes módulos que permitan administrar catálogos académicos, alumnos y otros procesos relacionados con una institución educativa.

## 3. Tecnologías utilizadas

| Tecnología | Descripción |
|---|---|
| Python | Lenguaje de programación principal. |
| Django 5.1.1 | Framework utilizado para el desarrollo del sistema. |
| SQLite | Sistema de gestión de base de datos. |
| HTML | Estructura de las páginas web. |
| CSS | Estilos y presentación de la interfaz. |
| JavaScript | Lenguaje para funcionalidades del lado del cliente. |
| Visual Studio Code | Entorno de desarrollo. |
| Git y GitHub | Control de versiones y alojamiento del código fuente. |

## 4. Módulos del sistema

El proyecto está organizado en los siguientes módulos:

### Inicio
Página principal del sistema, desde donde se puede acceder a las diferentes secciones de la aplicación.

### Catálogos
Módulo encargado de administrar información académica. Incluye los siguientes elementos:

- Carreras.
- Planes de estudio.
- Materias.
- Grupos.

Permite realizar operaciones de administración sobre los registros correspondientes.

### Inscripción
Módulo destinado a las funciones relacionadas con los procesos de inscripción escolar.

### Tutorías
Sección destinada a presentar información relacionada con el área de tutorías de la institución educativa.

### Usuarios
Módulo destinado a la captura de información de usuarios, incluyendo nombre, correo electrónico y datos de acceso.

### Alumnos
Módulo relacionado con la gestión de información de los estudiantes.

### Administración
El sistema utiliza Django Admin para facilitar la administración de los modelos y registros de la aplicación.

## 5. Estructura del proyecto

La organización general del proyecto contempla la siguiente estructura:

```text
SistemaEscolar/
│
├── inicio/
├── catalogos/
├── inscripcion/
├── tutorias/
├── usuarios/
├── alumnos/
│
├── templates/
├── static/
│
├── manage.py
├── db.sqlite3
└── entorno/
```

**Nota:** La estructura representa los módulos y elementos principales del proyecto. La carpeta `entorno` corresponde al entorno virtual local y no es necesario subirla al repositorio.

## 6. Instalación y configuración

Para ejecutar el proyecto localmente, es necesario contar con Python instalado.

### Paso 1. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
```

### Paso 2. Entrar a la carpeta

```bash
cd SistemaEscolar
```

### Paso 3. Crear un entorno virtual

```bash
py -m venv entorno
```

### Paso 4. Activar el entorno virtual

En Windows PowerShell:

```powershell
.\entorno\Scripts\Activate
```

### Paso 5. Instalar Django

```bash
python -m pip install Django==5.1.1
```

### Paso 6. Aplicar las migraciones

```bash
python manage.py migrate
```

### Paso 7. Verificar el proyecto

```bash
python manage.py check
```

### Paso 8. Ejecutar el servidor

```bash
python manage.py runserver
```

Finalmente, abrir el navegador y acceder a:

http://127.0.0.1:8000/

## 7. Panel de administración

Django proporciona un panel administrativo para gestionar los registros de la aplicación.

Para crear un superusuario:

```bash
python manage.py createsuperuser
```

Después de iniciar el servidor, acceder a:

http://127.0.0.1:8000/admin/

Ingresar con las credenciales configuradas durante la creación del superusuario.

## 8. Estado actual del proyecto

El desarrollo contempla los siguientes apartados:

- Estructura principal del sistema implementada.
- Configuración del entorno Django.
- Configuración de la base de datos SQLite.
- Módulo de catálogos con operaciones de administración.
- Secciones de inicio, alumnos, inscripción, tutorías y usuarios.
- Integración del panel administrativo de Django.

Algunas funcionalidades de inscripción y almacenamiento de información de usuarios todavía se encuentran pendientes de completar.

## 9. Ejecución del proyecto

Para iniciar el sistema es necesario activar el entorno virtual y ejecutar:

```bash
python manage.py runserver
```

El servidor estará disponible localmente en:

http://127.0.0.1:8000/

## 10. Autoría

Proyecto académico desarrollado como parte de las actividades de la asignatura de Sistemas Distribuidos y Cómputo en la Nube.

**Proyecto:** Sistema Escolar  
**Framework:** Django  
**Lenguaje:** Python  
**Base de datos:** SQLite  

---

*Este proyecto tiene fines académicos y educativos.*
