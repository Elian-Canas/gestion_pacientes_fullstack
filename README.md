# Sistema de Gestión de Pacientes

Sistema fullstack para la gestión de pacientes, desarrollado conforme a los requisitos de la prueba técnica de Sinergia 2025. Implementado con Laravel v12 siguiendo el patrón MVC y Vue.js 2.6+ en el frontend. El sistema permite crear, editar, listar, eliminar y visualizar pacientes con validaciones robustas. 

## 🛠️ Tecnologías

### Backend
- PHP 8.2+
- Laravel 12
- JWT Auth (tymon/jwt-auth) para autenticación
- Eloquent ORM para manejo de datos
- API Resources para transformación de respuestas
- Validación de requests con Form Requests

### Base de Datos
- MySQL 8.0+
- Migraciones y seeders para gestión de esquema

### Infraestructura
- Docker con PHP-FPM
- Composer para gestión de dependencias
- PHPUnit para pruebas automatizadas

## 🏗️ Estructura del Proyecto
```
gestion_pacientes_fullstack/
├── backend/              # Backend en Laravelv9
│   ├── app/              # Controllers, Models, Helpers, Validations
│   ├── database/         # Migraciones, seeds, backups
│   ├── config/           # Configuración de la aplicación
│   ├── public/           # Archivos estáticos
│   ├── tests/            # Tests unitarios PHPUnit
│   └── vendor/           # Dependencias con Composer
│
├── frontend/             # Aplicación Vue.js 2.6
│   ├── src/              # Componentes, vistas, store, servicios
│   ├── public/           # Assets públicos
│   ├── package.json      # Dependencias npm
│   ├── .env              # Variables de entorno
│   └── vue.config.js     # Configuración de Vue CLI
│
├── nginx/                # Configuración de servidor web reverse proxy
│   └── default.conf      # Configuración de Nginx
│
├── docker-compose.yml    # Orquestación de contenedores
└── README.md             # Documentación del proyecto
```


## 🔧 Instalación y Configuración

### 1. Clonar el repositorio

```bash
git clone --recurse-submodules https://github.com/Elian-Canas/gestion_pacientes_fullstack.git
cd gestion_pacientes_fullstack
```

### 2. Configurar variables de entorno
### 2.1 Configuracion Frontend .env
De acuerdo al archivo de ejemplo, crea un nuevo archivo .env en base al archivo .env.production. Dentro del archivo .env configurar las variables de entorno principalmente indicando la IP de su equipo *Frontend*:

```bash
cd frontend_pacientes
cp .env.production .env
Dirigirse al archivo src/config.js e indicar la IP del equipo en apiBaseUrl: "http://192.168.1.22:8080"
```

Dentro de la carpeta <b>gestion_pacientes_fullstack</b> en el archivo *docker-compose.yml* en la seccion contenedor *frontend - vue* indicar la IP del equipo: 
```bash
args:
  VUE_APP_API_BASE_URL=http://192.168.1.22:8080
```

Dentro del archivo *docker-compose.yml en la seccion contenedor mysql - environment* indicar las credenciales que desea definir para el acceso a la base de datos:
  - MYSQL_DATABASE: pacientes_db
  - MYSQL_USER: xxxxxx
  - MYSQL_PASSWORD: xxxxxx
  - MYSQL_ROOT_PASSWORD: xxxxxx
  - MYSQL_DEFAULT_AUTHENTICATION_PLUGIN: mysql_native_password

### 2.2 Configuracion Backend .env 
Crear el archivo .env dentro de la carpeta Backend definiendo las variables que se mencionan en el archivo .env.example. Definir nuevamente las credenciales de base de datos y coincidan con las definidas en el *docker-compose.yml*

```bash
cd backend_pacientes
cp .env.example .env
```
Ejemplo 

- DB_CONNECTION=mysql
- DB_HOST=mysql # nombre contenedor
- DB_PORT=3306
- DB_DATABASE=pacientes_db
- DB_USERNAME=elian_test
- DB_PASSWORD=xxxxxxxx

### 3. Construir e iniciar los contenedores Docker Compose (Proyecto Completo)
Previamente tener instalado en el equipo Docker y Docker-compose en su version >= v2.32
```bash
docker-compose up --build
```

### 4. Generar clave de aplicación, JWT, migraciones y seeders en el contenedor Backend
Una vez los contenedor esten corriendo ejecutar los siguientes comandos en consola
```bash
docker-compose exec php composer install
docker-compose exec php php artisan key:generate
```

Aqui te preguntara This will invalidate all existing tokens. Are you sure you want to override the secret key? (yes/no) escribir Yes y validar el .env JWT_SECRET que el campo contenga la llave
```bash
docker-compose exec php php artisan jwt:secret 
```

Ejecutar migraciones y tests
```bash
docker-compose exec php php artisan migrate --seed
docker-compose exec php php artisan test
```

### 5. Verificar APP 
Una vez finalizado los pasos anteriores para ingresar al portal IP Local + Puerto 8081 - http://192.168.1.22:8081/ 
Debe iniciar sesion con las credenciales del seeder admin@example.com y contraseña: 1234567890 


## 👨‍💻 Autor

**Elian Santiago Cañas**



