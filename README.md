# TP 11 – Reemplazo completo de reservas desde la web

## Descripción del proyecto

Este proyecto consiste en una aplicación web desarrollada con Node.js y Express que permite administrar reservas de salas mediante una interfaz web y una API REST.

En esta undécima entrega se incorpora la funcionalidad de **edición y reemplazo completo de reservas desde la web**, utilizando MongoDB Atlas como base de datos.

La actualización realizada desde la interfaz web utiliza el mismo servicio de reemplazo que la API, garantizando que ambas formas de modificación trabajen sobre los mismos datos y mantengan la coherencia de la información.

## Tecnologías utilizadas

- Node.js
- Express
- MongoDB Atlas
- Mongoose
- EJS (motor de plantillas)
- HTML y CSS
- JavaScript
- Bruno para pruebas de API
- Git y GitHub

## Funcionalidades

### Gestión de reservas desde la web

- Visualización del listado de reservas.
- Consulta del detalle de cada reserva.
- Registro de nuevas reservas.
- Acceso al formulario de edición de una reserva existente.
- Carga automática de los datos actuales en el formulario.
- Modificación completa de los datos de una reserva.
- Confirmación de los cambios mediante redirección HTTP 303.
- Cancelación de la edición sin guardar modificaciones.

### Edición y reemplazo completo

La aplicación permite modificar los siguientes campos:

1. Nombre del estudiante.
2. Correo electrónico.
3. Sala reservada.
4. Fecha.
5. Turno.
6. Cantidad de personas.
7. Estado de la reserva.

La actualización se realiza mediante la ruta:

`POST /reservas/:id/editar`

El identificador de la reserva se obtiene desde la URL y no desde el formulario.

La operación utiliza el servicio `servicioReservas.reemplazar`, compartido con la API REST.

### Validaciones implementadas

Antes de guardar los cambios, el sistema verifica:

- Que los campos obligatorios estén completos.
- Que el correo electrónico tenga un formato básico válido.
- Que la sala seleccionada sea una de las opciones permitidas.
- Que el turno sea Mañana, Tarde o Noche.
- Que la cantidad de personas sea un número entero entre 1 y 6.
- Que el estado sea pendiente o confirmada.
- Que se reciban únicamente los siete campos permitidos.

Si los datos no son válidos, el sistema muestra un mensaje de error y conserva los valores ingresados para que puedan corregirse sin completar nuevamente el formulario.

## Rutas principales

### Interfaz web

| Método | Ruta | Función |
|---|---|---|
| GET | `/` | Página de inicio |
| GET | `/reservas` | Listado de reservas |
| GET | `/reservas/nueva` | Formulario de nueva reserva |
| POST | `/reservas` | Registrar una reserva |
| GET | `/reservas/:id` | Ver detalle de una reserva |
| GET | `/reservas/:id/editar` | Mostrar formulario de edición |
| POST | `/reservas/:id/editar` | Reemplazar completamente una reserva |

### API REST

| Método | Ruta | Función |
|---|---|---|
| GET | `/api/reservas` | Listar reservas |
| GET | `/api/reservas/:id` | Consultar una reserva |
| POST | `/api/reservas` | Crear una reserva |
| PUT | `/api/reservas/:id` | Reemplazar una reserva |
| PATCH | `/api/reservas/:id` | Actualizar parcialmente una reserva |
| DELETE | `/api/reservas/:id` | Eliminar una reserva |

## Base de datos

Se utiliza MongoDB Atlas con la siguiente configuración:

- Base de datos: `reservas_salas_u11`
- Colección: `reservas`

Las reservas de prueba iniciales corresponden a:

- Ana Ejemplo.
- Bruno Ejemplo.

La conexión se configura mediante variables de entorno, evitando publicar credenciales o información privada en GitHub.

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
```

Ingresar a la carpeta del proyecto:

```bash
cd tp-11-salas-web-completa-mongodb
```

### 2. Instalar dependencias

```bash
npm ci
```

### 3. Configurar las variables de entorno

Crear un archivo `.env` en la raíz del proyecto tomando como referencia `.env.example`.

Completar las variables con los datos de conexión correspondientes a MongoDB Atlas.

**Importante:** El archivo `.env` contiene información privada y no debe subirse al repositorio.

### 4. Comprobar la conexión con MongoDB

```bash
node --env-file=.env scripts/comprobar-conexion.js
```

### 5. Ejecutar las verificaciones del proyecto

```bash
npm run check
```

### 6. Iniciar el servidor

```bash
node --env-file=.env src/index.js
```

Una vez iniciado, acceder desde el navegador a:

`http://localhost:3000`

## Pruebas realizadas

Se realizaron pruebas desde el navegador y mediante Bruno para verificar el funcionamiento de la aplicación.

| Prueba | Resultado |
|---|---|
| Acceso al formulario de edición | Correcto |
| Carga de los datos existentes | Correcto |
| Modificación de personas y estado desde la web | Correcto |
| Actualización de una reserva mediante API PUT | Correcto |
| Visualización de los cambios de API en la web | Correcto |
| Rechazo de datos inválidos | Correcto |
| Conservación de los valores ingresados ante errores | Correcto |
| Verificación de que los datos no cambien ante una actualización inválida | Correcto |
| Cancelación de la edición sin guardar cambios | Correcto |
| Persistencia de los datos luego de reiniciar el servidor | Correcto |
| Verificación de formato y código mediante `npm run check` | Correcto |

También se comprobó que la actualización realizada desde la web y desde la API modifica el mismo registro en MongoDB, conservando su identificador.

## Estructura general del proyecto

```text
tp-11-salas-web-completa-mongodb/
│
├── public/
│
├── scripts/
│   └── comprobar-conexion.js
│
├── src/
│   ├── config/
│   ├── controladores/
│   ├── middleware/
│   ├── modelos/
│   ├── rutas/
│   ├── servicios/
│   ├── app.js
│   └── index.js
│
├── views/
│   └── reservas/
│       ├── detalle.ejs
│       ├── nuevo.ejs
│       ├── editar.ejs
│       └── ...
│
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Consideraciones de seguridad

- Las credenciales de MongoDB se administran mediante variables de entorno.
- El archivo `.env` está excluido del repositorio mediante `.gitignore`.
- El archivo `.env.example` contiene únicamente valores de referencia, sin credenciales reales.
- La actualización completa utiliza una lista explícita de campos permitidos.
- El identificador de la reserva se obtiene desde los parámetros de la ruta.

## Conclusión

En este trabajo práctico se incorporó la funcionalidad de reemplazo completo de reservas desde la interfaz web, integrándola con el servicio existente y la API REST.

Se verificó el funcionamiento de los formularios, las validaciones, el manejo de errores, la sincronización entre web y API y la persistencia de los datos en MongoDB Atlas.

El proyecto permite administrar las reservas desde la web y desde la API, manteniendo la integridad y consistencia de la información.