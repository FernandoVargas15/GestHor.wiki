## 4.1. Inicio de Sesión

Pantalla inicial del sistema.
Permite iniciar sesión mediante:

- Correo institucional UNACH
- Contraseña personal
- Inicio de sesión mediante Google (OAuth2)

Incluye enlace: ¿Necesitas ayuda?

![Inicio de sesión](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/login.png)

---

## 4.2. ¿Necesitas Ayuda? (Contactar Administrador)

El usuario puede enviar una solicitud al administrador si no puede acceder.

Incluye:

- Correo registrado
- Motivo de la solicitud
- Enviar
- Volver al inicio

![Contactar Administrador](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/contactar-admin.png)

---

## 4.3. Panel del Administrador

Pantalla para la gestión total del sistema.

---

### 4.3.1. Dashboard Principal

Resumen general:

Indicador | Descripción
--------- | -----------
Total Docentes | Docentes registrados
Carreras | Carreras creadas
Salones | Total de salones
Horarios Activos | Horarios asignados

Incluye:

- Buscador
- Vista de horarios
- PDF/Excel
- Filtros

![Dashboard](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/admin-dashboard.png)

---

### 4.3.2. Gestión de Docentes

Permite:

- Registrar docente
- Editar
- Eliminar
- Buscar
- Establecer tipo de contrato

![Docentes](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/admin-docentes.png)

---

### 4.3.3. Gestión de Materias

Permite:

- Agregar
- Editar
- Eliminar
- Buscar

![Materias](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/admin-materias.png)

---

### 4.3.4. Planes de Estudio

Incluye:

- Crear carrera
- Elegir semestres
- Asignar materias

![Planes](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/admin-planes-estudio.png)

---

### 4.3.5. Gestión de Lugares, Edificios y Salones

Estructura:

Lugar → Edificio → Salón

Permite:

- Registrar lugares
- Registrar edificios
- Registrar salones
- Filtrar
- Editar / eliminar

![Lugares](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/admin-lugares.png)

---

### 4.3.6. Gestión de Horarios

Permite:

- Seleccionar docente
- Filtrar por carrera/semestre
- Seleccionar materia
- Elegir día y horas
- Lugar → Edificio → Salón
- Validación de empalmes

![Horarios](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/admin-horarios.png)

---

### 4.3.7. Solicitudes de Ayuda

Permite:

- Ver solicitudes
- Marcar atendida
- Generar credenciales
- Contactar docente

![Solicitudes](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/admin-solicitudes.png)

---

### 4.3.8. Configuración

Incluye:

- Tipos de contrato
- Períodos académicos

![Configuración](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/admin-configuracion.png)

---

# 4.4. Panel del Profesor

---

## 4.4.1. Mi Horario

El profesor puede:

- Ver horario
- Cambiar turno
- Exportar PDF/Excel

![Horario profesor](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/prof-horario.png)

---

## 4.4.2. Mis Materias

Permite:

- Buscar materia
- Agregar
- Ver materias asignadas
- Eliminar

![Mis materias profesor](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/prof-mis-materias.png)

---

## 4.4.3. Disponibilidad Horaria

El profesor puede:

- Marcar horas disponibles
- Seleccionar todo / limpiar todo
- Establecer horas máximas por día
- Preferencia de turno
- Agregar comentarios

![Disponibilidad profesor](https://raw.githubusercontent.com/FernandoVargas15/GestHor/main/wiki-images/prof-disponibilidad.png)

---

## 4.5. Ejemplos de Uso

### Crear carrera
1. Ir a Planes
2. Escribir nombre
3. Elegir semestres
4. Crear

### Registrar docente
1. Ir a Docentes
2. Llenar formulario
3. Guardar

### Asignar horario
1. Seleccionar docente
2. Elegir materia
3. Seleccionar día/horas
4. Salón
5. Guardar

### Exportar horario

[ PDF ]   [ Excel ]

---

## 4.6. Ejemplos de Código

### Petición a API

import axios from "axios";

export const obtenerDocentes = async () => {
  const { data } = await axios.get("/api/docentes");
  return data;
};

### Exportar PDF

HorarioPDFExporter.exportSchedule(
  schedule,
  tipo,
  nombreProfesor || "Profesor"
);

### Hook título de pestaña

useEffect(() => {
  document.title = `${title} | GestHor`;
}, [title]);

---

## 4.7. Comandos para ejecutar el sistema

### Backend

cd backend
npm install
npm run dev

### Frontend

cd frontend
npm install
npm run dev

### Iniciar servicios (Linux / WSL)

sudo systemctl start postgresql
sudo systemctl start apache2

### Conectarse a PostgreSQL

psql -U postgres -d GestHor

### Ejecutar script SQL

psql -U postgres -d GestHor -f ejecutarFinal.sql
