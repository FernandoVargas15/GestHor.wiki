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

### Frontend:

* Librería: React

* Herramienta de Construcción: Vite

* Enrutamiento: React Router DOM

* Cliente HTTP: Axios

* Exportación: jspdf y ExcelJS

### Backend:

* Framework: Express

* Autenticación: JSON Web Tokens (jsonwebtoken), bcrypt, Passport (incluyendo Google OAuth 2.0)

* Servicios: Nodemailer (para envío de correos SMTP)
### Base de Datos:

* Motor: PostgreSQL

* Driver: pg-promise