# Trabajo práctico 11

## Descripción

Aplicación web desarrollada con Node.js, Express, EJS y MongoDB Atlas para gestionar reservas de salas de estudio.

El sistema permite consultar, crear y modificar reservas. En este trabajo práctico se incorpora la edición completa de una reserva desde la interfaz web, permitiendo modificar todos sus datos y guardar los cambios en MongoDB.

## Tecnologías utilizadas

- Node.js
- Express
- EJS
- MongoDB Atlas
- Mongoose
- Morgan
- Prettier
- ESLint

## Instalación

Para instalar las dependencias del proyecto:

```bash
npm ci
```

Crear un archivo `.env` a partir de `.env.example` y configurar las variables de entorno.

## Variables de entorno

El archivo `.env.example` contiene las variables necesarias para ejecutar el proyecto:

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb+srv://usuario:password@cluster.mongodb.net/reservas_salas_u11
```

Configurar `MONGODB_URI` con la URI correspondiente a MongoDB Atlas y la base de datos `reservas_salas_u11`.

No subir el archivo `.env` al repositorio, ya que contiene información privada.

## Ejecución

Comprobar el formato y la calidad del código:

```bash
npm run check
```

Comprobar la conexión con MongoDB:

```bash
npm run db:comprobar
```

Iniciar la aplicación:

```bash
npm start
```

La aplicación estará disponible en:

http://localhost:3000

## Funcionalidades

La aplicación permite:

- Consultar el listado de reservas.
- Consultar el detalle de una reserva.
- Crear nuevas reservas.
- Consultar reservas mediante la API.
- Realizar consultas con filtros, ordenamiento y paginación.
- Modificar completamente una reserva desde la API mediante PUT.
- Editar una reserva desde un formulario web.
- Validar los datos ingresados antes de guardar los cambios.

## Edición de reservas desde la web

Se incorpora un formulario que permite modificar los siete campos de una reserva existente:

- Estudiante.
- Correo electrónico.
- Sala.
- Fecha.
- Turno.
- Cantidad de personas.
- Estado.

El formulario carga los datos actuales de la reserva para permitir su modificación.

### Rutas de edición

**Mostrar el formulario de edición:**

```http
GET /reservas/:id/editar
```

Obtiene la reserva correspondiente al identificador y muestra el formulario con sus datos actuales.

**Guardar los cambios:**

```http
POST /reservas/:id/editar
```

Envía los siete campos del formulario y realiza el reemplazo completo de la reserva.

Cuando la modificación es correcta, la aplicación responde con una redirección HTTP 303 hacia el detalle de la reserva.

Si los datos ingresados no son válidos, se muestra nuevamente el formulario con los valores enviados y el error correspondiente.

## Validaciones de la edición

Se controlan los siguientes datos:

- Los textos obligatorios no pueden estar vacíos.
- El correo electrónico debe contener el carácter @.
- La sala debe ser Sala Norte, Sala Sur o Sala Multimedia.
- El turno debe ser Mañana, Tarde o Noche.
- La cantidad de personas debe ser un número entero entre 1 y 6.
- El estado debe ser pendiente o confirmada.

También se controla que no se reciban campos adicionales que no formen parte de la reserva.

Las solicitudes con datos inválidos devuelven un error HTTP 400.

Si el identificador no tiene un formato válido, se responde con HTTP 400. Si el identificador es válido pero la reserva no existe, se responde con HTTP 404.

## API de reservas

La API permite realizar operaciones sobre las reservas.

### Listar reservas

```http
GET /api/reservas
```

Obtiene las reservas disponibles.

### Consultar una reserva

```http
GET /api/reservas/ID_DE_RESERVA
```

Reemplazar `ID_DE_RESERVA` por un identificador válido.

### Crear una reserva

```http
POST /api/reservas
```

Permite registrar una nueva reserva mediante un cuerpo JSON.

### Reemplazar una reserva

```http
PUT /api/reservas/ID_DE_RESERVA
```

Permite reemplazar todos los datos de una reserva existente mediante un cuerpo JSON.

### Modificar parcialmente una reserva

```http
PATCH /api/reservas/ID_DE_RESERVA
```

Permite modificar parcialmente los datos de una reserva mediante la API.

### Eliminar una reserva

```http
DELETE /api/reservas/ID_DE_RESERVA
```

Permite eliminar una reserva mediante la API.

## Estado de la aplicación

La aplicación dispone de un endpoint para consultar su estado:

```http
GET /estado
```

## Base de datos

La aplicación utiliza MongoDB Atlas.

Base de datos:

`reservas_salas_u11`

Colección:

`reservas`

Las reservas se almacenan y consultan mediante Mongoose.

## Evidencias

Se incluye la carpeta `evidencias/` con capturas de las pruebas realizadas.

Las evidencias permiten comprobar el funcionamiento del listado, la creación y consulta de reservas, la edición completa desde la web, las validaciones del formulario y las operaciones de la API.

## Estructura del proyecto

```text
tp-11-salas-web-completa-mongodb/
├── evidencias/
├── public/
│   └── css/
├── scripts/
├── src/
│   ├── config/
│   ├── controladores/
│   ├── middleware/
│   ├── modelos/
│   ├── rutas/
│   ├── servicios/
│   ├── app.js
│   └── index.js
├── views/
│   ├── layouts/
│   └── reservas/
├── .env.example
├── .gitignore
├── eslint.config.js
├── package.json
├── package-lock.json
└── README.md
```

## Entrega

El proyecto incluye el código fuente, los archivos de configuración, las dependencias, las evidencias de las pruebas realizadas y la documentación necesaria para su instalación, ejecución y uso.