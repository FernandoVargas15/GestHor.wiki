## 4.1. Inicio de Sesión

El sistema inicia con una pantalla donde el usuario debe autenticarse usando:

- Correo institucional UNACH  
- Contraseña personal  
- Inicio de sesión con Google (OAuth2)

Puedes insertar tu captura así:

```md
![Inicio de sesión](../wiki-images/login.png)
```

---

## 4.2. Panel del Administrador

El Panel del Administrador contiene todas las herramientas para administrar el sistema: docentes, materias, carreras, lugares, horarios y solicitudes.

---

### 4.2.1. Dashboard Principal

El dashboard muestra un resumen general:

| Indicador | Descripción |
|----------|-------------|
| **Total Docentes** | Número total de docentes registrados |
| **Carreras** | Carreras creadas en el sistema |
| **Salones** | Total de salones disponibles |
| **Horarios Activos** | Horarios asignados |

Incluye también:

- Buscador de docentes  
- Visualización de horarios por turno o salón  
- Exportación en **PDF** y **Excel**

```md
![Dashboard](../wiki-images/dashboard.png)
```

---

### 4.2.2. Gestión de Docentes

Permite:

- Registrar nuevos docentes  
- Editar información existente  
- Eliminar docentes  
- Buscar por nombre, matrícula o correo  
- Asignar tipo de contrato (prioridad)

```md
![Docentes](../wiki-images/docentes.png)
```

---

### 4.2.3. Catálogo de Materias

Permite gestionar el catálogo completo de asignaturas:

- Agregar nuevas materias  
- Editar materias existentes  
- Eliminar materias  
- Buscar materias por nombre  

```md
![Materias](../wiki-images/materias.png)
```

---

### 4.2.4. Planes de Estudio

En esta sección se administran las carreras de la institución:

- Crear nuevas carreras  
- Seleccionar número de semestres  
- Asignar materias por semestre  
- Editar o eliminar carreras  

```md
![Planes de estudio](../wiki-images/planes.png)
```

---

### 4.2.5. Gestión de Lugares, Edificios y Salones

El sistema maneja la infraestructura académica mediante una estructura jerárquica:

```
Lugar → Edificio → Salón
```

Acciones disponibles:

- Registrar lugares  
- Registrar edificios dentro de un lugar  
- Registrar salones dentro de un edificio  
- Filtrar por tipo  
- Editar y eliminar registros  

```md
![Lugares](../wiki-images/lugares.png)
```

---

### 4.2.6. Gestión de Horarios

Desde esta sección se asignan horarios a los docentes:

- Seleccionar docente  
- Filtrar por carrera y semestre  
- Seleccionar materia  
- Elegir día, hora inicio y hora fin  
- Seleccionar lugar → edificio → salón  
- Validación automática de empalmes  

```md
![Horarios](../wiki-images/horarios.png)
```

---

### 4.2.7. Solicitudes de Ayuda

Aquí el administrador gestiona solicitudes de recuperación enviadas por docentes:

- Ver solicitudes pendientes  
- Generar nuevas contraseñas  
- Marcar como atendidas  
- Contactar al docente  

```md
![Solicitudes](../wiki-images/solicitudes.png)
```

---

### 4.2.8. Configuración

Opciones administrativas:

- Tipos de contrato  
- Períodos académicos  

```md
![Configuración](../wiki-images/configuracion.png)
```

---

## 4.3. Panel del Profesor

El panel del profesor está orientado a consulta.

---

### 4.3.1. Dashboard del Profesor

Incluye:

- Bienvenida  
- Información del usuario  
- Accesos rápidos  

```md
![Dashboard profesor](../wiki-images/prof-dashboard.png)
```

---

### 4.3.2. Mis Materias

Lista de materias asignadas al docente:

- Visualizar materias  
- Filtrar por turno  
- Consultar detalles  

```md
![Mis materias](../wiki-images/prof-materias.png)
```

---

### 4.3.3. Mi Horario

El docente puede visualizar y descargar su horario:

- Vista semanal  
- Cambio de turno  
- Exportación **PDF** o **Excel**

```md
![Mi horario](../wiki-images/prof-horario.png)
```

---

### 4.3.4. Solicitar Ayuda

Formulario para solicitar recuperación de contraseña.

```md
![Ayuda profesor](../wiki-images/prof-ayuda.png)
```

---

## 4.4. Ejemplos de Uso (Flujos Comunes)

---

### Crear una Nueva Carrera

1. Ir a **Planes de Estudio**  
2. Escribir nombre de la carrera  
3. Seleccionar número de semestres  
4. Clic en **Crear carrera**

---

### Registrar un Docente

1. Abrir **Docentes**  
2. Completar formulario  
3. Guardar  

---

### Asignar un Horario

1. Ir a **Horarios**  
2. Seleccionar docente  
3. Elegir materia, día y horas  
4. Seleccionar lugar → edificio → salón  
5. Guardar horario  

---

### Exportar Horario en PDF/Excel

Disponible desde:

- Dashboard Administrador  
- Panel del Profesor  

```
[ PDF ]   [ Excel ]
```

---

## 4.5. Ejemplos de Código

---

### Llamada a la API (Axios)

```js
import axios from "axios";

export const obtenerDocentes = async () => {
  const { data } = await axios.get("/api/docentes");
  return data;
};
```

---

### Exportación en PDF

```js
HorarioPDFExporter.exportSchedule(
  schedule,
  tipo,
  nombreProfesor || "Profesor"
);
```

---

### Hook para actualizar título de página

```js
useEffect(() => {
  document.title = `${title} | GestHor`;
}, [title]);
```

---

## 4.6. Comandos para Ejecutar el Proyecto

---

### Instalar dependencias

```bash
cd backend
npm install

cd ../frontend
npm install
```

### Iniciar backend

```bash
npm run dev
```

### Iniciar frontend

```bash
npm run dev
```

### Acceder a PostgreSQL

```bash
psql -U postgres -d GestHor
```

### Ejecutar script SQL

```bash
psql -U postgres -d GestHor -f ejecutarFinal.sql
```

---

## 4.7. Requisitos Previos

- Node.js 18+  
- PostgreSQL 15+  
- React + Vite  
- Navegador moderno  
- Correo institucional UNACH o Google  

