# SportSpot

Aplicación web para la búsqueda y reserva de instalaciones deportivas. Permite consultar instalaciones, comprobar su disponibilidad, realizar reservas, gestionar pagos y valorar las instalaciones.

Este repositorio contiene los archivos necesarios para desplegar SportSpot mediante Docker Compose, utilizando imágenes Docker publicadas en GitHub Container Registry (GHCR). No es necesario descargar ni compilar el código fuente.

## 1. Requisitos previos

Antes de iniciar la aplicación, es necesario tener instalado:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/).
- Git, para clonar este repositorio.

Docker Desktop debe estar iniciado antes de ejecutar los comandos.

## 2. Descargar el proyecto

Clonar el repositorio:

```bash
git clone https://github.com/albertoga93-UOC/SportSpot-App.git
```

Acceder a la carpeta:

```bash
cd SportSpot-App
```

## 3. Configurar las variables de entorno

Crear el archivo `.env` a partir del archivo de ejemplo:

**Windows (CMD):**
```cmd
copy .env.example .env
```

**Linux / macOS:**
```bash
cp .env.example .env
```

Abrir el archivo `.env` y completar las variables de configuración.

### PostgreSQL

Configurar una contraseña para la base de datos:

```env
POSTGRES_DB=tfg
POSTGRES_USER=tfg
POSTGRES_PASSWORD=TU_CONTRASENA
POSTGRES_PORT=5433
POSTGRES_SSLMODE=prefer
```

El puerto `5433` corresponde al puerto del equipo anfitrión. Dentro de Docker, PostgreSQL utiliza el puerto `5432`.

### JWT

Indicar una clave secreta segura de al menos 32 caracteres:

```env
JWT_SECRET=TU_CLAVE_SECRETA_DE_AL_MENOS_32_CARACTERES
```

### Correo electrónico

Para el envío de correos electrónicos se utiliza una cuenta de Gmail con una contraseña de aplicación.

Es necesario configurar una cuenta de Gmail y generar una contraseña de aplicación desde la configuración de seguridad de Google.

Completar las siguientes variables:

```env
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USER=TU_CORREO@gmail.com
MAIL_PASSWORD=TU_CONTRASENA_DE_APLICACION
MAIL_AUTH=true
MAIL_STARTTLS=true
MAIL_FROM=TU_CORREO@gmail.com
```

La contraseña de aplicación es distinta de la contraseña habitual de Gmail.

### Cloudinary

La aplicación utiliza Cloudinary para almacenar las imágenes de las instalaciones deportivas.

Es necesario crear una cuenta gratuita en [Cloudinary](https://cloudinary.com/) y obtener la URL de configuración desde el panel de la cuenta.

Completar:

```env
CLOUDINARY_URL=cloudinary://API_KEY:API_SECRET@CLOUD_NAME
```

Sustituir los valores de ejemplo por las credenciales de la propia cuenta.

**Importante:** el archivo `.env` contiene credenciales privadas. No debe compartirse ni subirse a GitHub.

## 4. Iniciar la aplicación

Una vez configurado el archivo `.env`, descargar las imágenes Docker:

```bash
docker compose pull
```

Iniciar los servicios:

```bash
docker compose up -d
```

Docker Compose iniciará automáticamente los siguientes servicios:

- **Frontend:** interfaz web de SportSpot.
- **Backend:** API REST desarrollada con Spring Boot.
- **PostgreSQL:** base de datos de la aplicación.
- **Kafka:** sistema de mensajería para los eventos de la aplicación.

La primera ejecución puede tardar unos minutos mientras se descargan las imágenes y se inicializan los servicios.

## 5. Acceder a la aplicación

Una vez iniciados los contenedores, acceder desde el navegador:

[http://localhost:5173](http://localhost:5173)

La aplicación estará disponible cuando los servicios hayan terminado de arrancar.

## 6. Datos de demostración

El repositorio incluye un volcado SQL con datos de demostración que se importa automáticamente al inicializar PostgreSQL por primera vez.

Estos datos incluyen:

- 2 usuarios de demostración.
- 11 instalaciones deportivas.
- 77 reservas.
- 77 pagos.
- 33 valoraciones.

Usuarios disponibles:

| Tipo de usuario | Correo electrónico |
|---|---|
| Propietario | propietario@gmail.com |
| Cliente | cliente@gmail.com |

Las contraseñas de demostración se facilitan junto con las instrucciones de acceso.

## 7. Comprobar el estado de los servicios

Para comprobar que los contenedores están funcionando:

```bash
docker compose ps
```

Para consultar los registros del backend:

```bash
docker compose logs -f backend
```

Para consultar los registros de cualquier otro servicio:

```bash
docker compose logs -f
```

## 8. Detener la aplicación

Para detener los servicios:

```bash
docker compose down
```

Este comando detiene y elimina los contenedores y la red, pero conserva los volúmenes de datos.

Para volver a iniciar la aplicación:

```bash
docker compose up -d
```

### Reiniciar la base de datos de demostración

El archivo SQL se importa únicamente cuando PostgreSQL inicializa un volumen de datos vacío.

Si se desea volver a cargar la base de datos de demostración desde cero, se pueden eliminar los contenedores y los volúmenes:

```bash
docker compose down -v
docker compose up -d
```

**Advertencia:** el comando `docker compose down -v` elimina los datos persistentes de PostgreSQL y Kafka de este despliegue. Cualquier dato creado durante el uso de la aplicación se perderá.

## 9. Tecnologías utilizadas

- **Frontend:** React.
- **Backend:** Java y Spring Boot.
- **Base de datos:** PostgreSQL.
- **Mensajería:** Apache Kafka.
- **Imágenes:** Cloudinary.
- **Contenedores:** Docker y Docker Compose.

---

Proyecto desarrollado como Trabajo de Fin de Grado del Grado de Ingeniería Informática de la Universitat Oberta de Catalunya (UOC).
