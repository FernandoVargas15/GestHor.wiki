# Objetivo del proyecto
El objetivo principal es desarrollar e implementar un sistema de gestión de horarios para la UNACH que solucione la problemática de la planificación manual , la cual genera duplicación de horarios, conflictos de disponibilidad, sobrecarga docente y desorganización. El sistema busca agilizar la creación, modificación y control de horarios, asegurando una distribución equitativa y libre de conflictos.


## Alcance 
El sistema cubre las siguientes funcionalidades:
* Gestión de Usuarios: Autenticación de usuarios (Administradores y Docentes) y recuperación de contraseñas. Incluye autenticación mediante Google OAuth.
* Módulo de Administración: Funcionalidad CRUD (Crear, Leer, Modificar, Eliminar) para Docentes , Salones (Aulas) y Planes Educativos (Materias).
* Gestión de Horarios (Admin): Creación de horarios , asignación de clases y un módulo de validación para detectar y evitar conflictos de superposición (docentes, materias, aulas).
* Módulo Docente: Consulta de horario personal e indicación de disponibilidad horaria.
* Exportación: Capacidad de descargar horarios en formato PDF.


El proyecto se centra exclusivamente en la gestión de horarios docentes y disponibilidad, por lo que no cubre la gestión del rol de estudiantes, inscripciones o calificaciones.

## Tecnologías usadas
El proyecto sigue una arquitectura cliente-servidor con una API REST.

### Tecnologías de Frontend
Las dependencias de producción son:

* axios

* bcrypt

* exceljs

* jsonwebtoken

* jspdf

* jspdf-autotable

* prop-types

* react

* react-dom

* react-icons

* react-router-dom

* xlsx

### Entorno de desarrollo (Frontend):

* vite

* eslint

### Tecnologías de Backend
Las dependencias de producción son:

* bcrypt

* cors

* dotenv

* express

* express-session

* jsonwebtoken

* multer

* nodemailer

* passport

* passport-google-oauth20

* pg

* pg-promise

* Entorno de desarrollo (Backend):

* nodemon

### Base de Datos y Servicios
* Base de Datos: PostgreSQL

* Servidor Web (para BD): Apache2 (para la interfaz de pgAdmin4)