


Esta sección detalla el proceso completo para configurar el entorno de desarrollo y ejecutar la aplicación GestHor de forma local.

### 1.1. Requisitos Previos

Antes de comenzar, es necesario asegurar que el siguiente software esté instalado en el sistema:

  * **Node.js**: Requerido para `npm`.
  * **PostgreSQL**: Motor de base de datos requerido por el backend.
  * **Git**: Sistema de control de versiones necesario para clonar el repositorio.
  * **Apache2** (Opcional): Recomendado en la documentación para la interfaz web `pgAdmin4`.

### 1.2. Instalación de Dependencias

1.  **Clonar el Repositorio**: Obtener el código fuente desde GitHub.
    ```
    git clone https://github.com/FernandoVargas15/GestHor.git
    ```
2.  **Acceder al Directorio del Proyecto**:
    ```
    cd GestHor
    ```
3.  **Instalar Dependencias del Backend**:
    Navegar al directorio `backend/` y ejecutar la instalación de paquetes.
    ```
    cd backend
    npm install
    ```
4.  **Instalar Dependencias del Frontend**:
    Regresar a la raíz del proyecto (`GestHor/`), navegar al directorio `frontend/` y ejecutar la instalación.
    ```
    cd ../frontend
    npm install
    ```

### 1.3. Configuración de la Base de Datos

1.  **Iniciar el Servicio PostgreSQL**: Asegurarse de que el motor de la base de datos esté en ejecución.
    ```
    sudo systemctl start postgresql
    ```
2.  **Crear la Base de Datos**: Se debe crear una base de datos. El nombre por defecto esperado por la aplicación es `GesThor`.
3.  **Ejecutar Scripts SQL**: Utilizar una herramienta (como `psql` o `pgAdmin4`) para ejecutar el archivo SQL provisto en el repositorio (ejecutarFinal.sql). Esto creará el esquema, las tablas y las relaciones necesarias.
4.  **Datos de Prueba (Opcional)**: El archivo `README.md` incluye sentencias `INSERT` para poblar la base de datos con usuarios de prueba (Administrador y Profesor).

### 1.4. Configuración de Variables de Entorno

El backend requiere un archivo de configuración de entorno para gestionar las credenciales de la base de datos, los secretos de autenticación y otras configuraciones de servicio.

1.  **Crear el Archivo**: El archivo debe ubicarse en la ruta `GestHor/backend/.env`.

2.  **Añadir Variables**: Copiar el siguiente contenido en el archivo `.env` y reemplazar los valores de ejemplo por las credenciales reales obtenidas.

    ```
    PORT= 3000

    DB_USER=postgres
    DB_PASSWORD=tu_contraseña_postgres
    DB_HOST=localhost
    DB_PORT=5432
    DB_NAME=GestHor 

    # JWT Configuration
    JWT_SECRET=TU_CLAVE_SECRETA_JWT_GENERADA
    JWT_EXPIRES_IN=15m

    # Google OAuth Configuration
    GOOGLE_CLIENT_ID=TU_GOOGLE_CLIENT_ID
    GOOGLE_CLIENT_SECRET=TU_GOOGLE_CLIENT_SECRET
    GOOGLE_CALLBACK_URL=http://localhost:3000/api/auth/google/callback

    # Session Configuration
    SESSION_SECRET=TU_CLAVE_SECRETA_DE_SESION_GENERADA

    # Frontend URL
    FRONTEND_URL=http://localhost:5173

    # Configuración de Email SMTP
    APP_NAME=GestHor
    APP_URL=http://localhost:5173

    # Configuración Gmail
    SMTP_HOST=smtp.gmail.com
    SMTP_PORT=587
    SMTP_SECURE=false
    SMTP_USER=tu_email_de_envio@gmail.com
    SMTP_PASSWORD=TU_CONTRASENA_DE_APLICACION_GMAIL
    SMTP_FROM_EMAIL=tu_email_de_envio@gmail.com
    SMTP_TLS_REJECT_UNAUTHORIZED=false
    ```

### 1.4.1. Obtención de Credenciales de Entorno

Para completar el archivo `.env`, es necesario generar varias credenciales de servicios externos:

  * **Claves Secretas (JWT y Sesión)**:
    Para `JWT_SECRET` y `SESSION_SECRET`, se deben utilizar cadenas de texto largas, complejas y aleatorias. Se pueden generar mediante herramientas como OpenSSL:

    ```
    # Ejemplo de generación de clave segura
    openssl rand -base64 32
    ```

  * **Credenciales de Google OAuth (GOOGLE\_CLIENT\_ID, GOOGLE\_CLIENT\_SECRET)**:
```
       1.  Ir a la [[Consola de Google Cloud](https://console.cloud.google.com/)](https://console.cloud.google.com/).
       2.  Crear un nuevo proyecto o seleccionar uno existente.
       3.  Ir a "APIs y servicios" \> "Credenciales".
       4.  Hacer clic en "Crear credenciales" y seleccionar "ID de cliente de OAuth".
       5.  Configurar la "Pantalla de consentimiento de OAuth" si es la primera vez.
       6.  Seleccionar "Aplicación web" como tipo de aplicación.
       7.  En "URI de redirección autorizados", añadir la URL de callback del backend: `http://localhost:3000/api/auth/google/callback`.
       8.  Al crear, se mostrarán el `CLIENT_ID` y el `CLIENT_SECRET`.
```
   * **Contraseña de Aplicación SMTP (SMTP\_PASSWORD)**:
     No se debe usar la contraseña normal de la cuenta de Gmail. En su lugar, se requiere una "Contraseña de Aplicación".

    1.  Asegurarse de tener habilitada la "Verificación en dos pasos" en la cuenta de Google.
    2.  Ir a la configuración de [[Seguridad de la Cuenta de Google](https://myaccount.google.com/security)](https://myaccount.google.com/security).
    3.  En "Cómo inicias sesión en Google", seleccionar "Contraseñas de aplicaciones".
    4.  Seleccionar "Correo" como la aplicación y "Otro (nombre personalizado)" como el dispositivo.
    5.  Asignar un nombre (ej. "GestHor Local").
    6.  Google generará una contraseña de 16 caracteres. Esta es la contraseña que se debe usar para `SMTP_PASSWORD`.

### 1.5. Ejecución Inicial

Para operar la aplicación, ambos servicios (backend y frontend) deben iniciarse.

1.  **Iniciar Backend**: Desde el directorio `backend/`:

    ```
    npm run dev
    ```

    El servidor se ejecutará en el puerto especificado en el archivo `.env` (por defecto, `PORT=3000`).

2.  **Iniciar Frontend**: Desde el directorio `frontend/`:

    ```
    npm run dev
    ```

    El servidor de desarrollo de Vite se iniciará, comúnmente en el puerto `5173` (`http://localhost:5173`), tal como se define en la variable `FRONTEND_URL` del entorno del backend.

Es imperativo que el servicio backend se encuentre en ejecución para que el frontend pueda establecer comunicación con la API.