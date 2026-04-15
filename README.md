# 🚀 Laravel Breeze — Login & Registro

---

## 🎯 Objetivo del Laboratorio

El objetivo de este laboratorio es instalar y configurar el entorno de desarrollo necesario para trabajar con **Laravel**, incluyendo PHP, Composer y WampServer, y crear una aplicación web básica con sistema de **login y registro de usuarios** utilizando el paquete **Laravel Breeze**. Al finalizar, se tendrá un proyecto funcional con autenticación completa, base de datos configurada y el entorno listo para el desarrollo de aplicaciones web con el framework.

---

## 📖 Introducción — Arquitectura MVC en Laravel

Laravel sigue el patrón de diseño **MVC (Modelo - Vista - Controlador)**, que separa la lógica de negocio, la presentación y el acceso a datos. Las carpetas principales del proyecto son:

| Carpeta | Rol en MVC | Descripción |
|---------|-----------|-------------|
| `app/Models/` | **Modelo** | Clases que representan las tablas de la base de datos e interactúan con Eloquent ORM. Ej: `User.php` |
| `app/Http/Controllers/` | **Controlador** | Contiene la lógica de negocio. Recibe peticiones, procesa datos y devuelve respuestas. Ej: controladores de `Auth/` |
| `resources/views/` | **Vista** | Plantillas Blade (`.blade.php`) que generan el HTML que ve el usuario. Ej: `auth/login.blade.php` |
| `routes/web.php` | **Rutas** | Define las URLs de la aplicación y las asocia a un controlador o función. |
| `database/migrations/` | **Base de datos** | Archivos que definen la estructura de las tablas. Se ejecutan con `php artisan migrate`. |

> Con **Laravel Breeze**, todos los controladores, rutas y vistas de autenticación se generan automáticamente al ejecutar `php artisan breeze:install`.

---

## 📋 Prerrequisitos

### 🖥️ Sistema Operativo

| SO | Versión |
|----|---------|
| 🪟 Windows | 10 / 11 (64-bit) |
| 🐧 Linux | Ubuntu 22.04+ / Debian 11+ |
| 🍎 macOS | Ventura 13+ |

---

### 🛠️ Ecosistema de Desarrollo

| Tecnología | Versión utilizada | Notas |
|------------|-------------------|-------|
| 🐘 **PHP** | 8.4.15 | Versión 8.0 o superior requerida |
| 🎼 **Composer** | 2.9.5 | Última versión estable |
| 🧰 **Laravel Installer** | 5.25.3 | Instalado vía Composer |
| 🌐 **Servidor Web** | Apache (via WampServer) | Apache o Nginx |
| 🗄️ **Base de Datos** | MySQL | Incluida en WampServer |
| 📦 **NPM** | Incluido con Node.js | Para compilar assets de Breeze |
| 💻 **Editor de Código** | Visual Studio Code | Recomendado |

---

### 📦 Entorno de Desarrollo Local

Se utilizó **[WampServer](https://www.wampserver.com/)** como entorno de desarrollo local, el cual incluye:

- ✅ Servidor web Apache
- ✅ PHP 8.x
- ✅ MySQL / MariaDB
- ✅ phpMyAdmin para gestión visual de la base de datos

> Alternativas válidas: **XAMPP**, **Laragon**, **Herd (macOS/Windows)**

---

## 🧪 Tecnologías Utilizadas

![PHP](https://img.shields.io/badge/PHP-8.4.15-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-Breeze-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-2.9.5-885630?style=for-the-badge&logo=composer&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-WampServer-D22128?style=for-the-badge&logo=apache&logoColor=white)
![NPM](https://img.shields.io/badge/NPM-Frontend-CB3837?style=for-the-badge&logo=npm&logoColor=white)
![VSCode](https://img.shields.io/badge/VS_Code-Editor-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

---

## ⚙️ Secuencia de Instalación y Comandos

### 1. Verificar PHP y Composer (previamente instalado con un Composer-Setup.exe)

```bash
php --version
# PHP 8.4.15

composer --version
# Composer version 2.9.5
```

### 2. Instalar Laravel Installer globalmente

```bash
composer global require laravel/installer
```

### 3. Crear el proyecto Laravel

```bash
laravel new PruebaRegistroLaravel
```

> Durante `laravel new`, el instalador puede mostrar un asistente interactivo donde se eligen opciones como el tipo de base de datos (MySQL, SQLite, etc.), ejecución de migraciones y otras configuraciones iniciales. Estas preguntas forman parte normal del proceso de creación del proyecto. Elige MySQL y sí a todo.

O usando Composer directamente:

```bash
composer create-project laravel/laravel PruebaRegistroLaravel
```

### 4. Instalar dependencias del proyecto con Composer

Una vez dentro del directorio del proyecto:

```bash
cd PruebaRegistroLaravel
composer install
```

> Este comando lee el archivo `composer.json` e instala todas las dependencias PHP en la carpeta `vendor/`. Es necesario ejecutarlo siempre que se clone el repositorio.

### 5. Configurar el archivo `.env`

Editar `.env` con los datos de la base de datos local:

```env
APP_NAME=Laravel
APP_ENV=local
APP_KEY=                        # Se genera en el siguiente paso
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_breeze      # ← Nombre de la BD creada en phpMyAdmin
DB_USERNAME=root                # ← Usuario de MySQL (WampServer: root)
DB_PASSWORD=                    # ← Contraseña (WampServer: vacía por defecto)
```

### 6. Generar la clave de la aplicación

```bash
php artisan key:generate
```

### 6.1 Refrescar la configuración (recomendado)

Si realizaste cambios en `.env` y notas que Laravel no los refleja, limpia y vuelve a generar la caché de configuración:

```bash
php artisan config:clear
php artisan config:cache
```

### 7. Instalar Laravel Breeze

```bash
composer require laravel/breeze --dev
php artisan breeze:install
```

> Al ejecutar `breeze:install` se seleccionó **Blade** como stack de plantillas.

### 8. Instalar dependencias de Node y compilar assets

```bash
npm install
npm run dev
```

> `npm install` descarga los paquetes de frontend (Tailwind CSS, Vite, etc.) definidos en `package.json`. `npm run dev` compila los assets para el entorno de desarrollo.

### 9. Ejecutar las migraciones

```bash
php artisan migrate
```

### 10. Levantar el servidor de desarrollo

```bash
php artisan serve
```

La aplicación estará disponible en: [http://localhost:8000](http://localhost:8000)

---

## 🗄️ Base de Datos

### Configuración en WampServer

WampServer provee MySQL con **phpMyAdmin** accesible en `http://localhost/phpmyadmin`. Se debe crear manualmente la base de datos antes de correr las migraciones:

1. Iniciar los servicios de Apache y MySQL desde el panel de WampServer
2. Abrir phpMyAdmin (`http://localhost/phpmyadmin`)
3. Crear una nueva base de datos (ej: `laravel_breeze`)
4. Configurar `DB_DATABASE`, `DB_USERNAME` y `DB_PASSWORD` en el archivo `.env`

### Aspectos clave del `.env` relacionados a la BD

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_breeze
DB_USERNAME=root
DB_PASSWORD=
```

### Comandos de Migración

```bash
# Ejecutar todas las migraciones pendientes y crear las tablas
php artisan migrate

# Ver el estado actual de cada migración
php artisan migrate:status

# Rehacer todas las migraciones desde cero (borra y recrea las tablas)
php artisan migrate:fresh
```

### 💾 Respaldo de la Base de Datos

Se incluye un respaldo de la base de datos en el repositorio, generado con el siguiente comando:

```bash
# Reemplaza esta ruta por la ruta de mysqldump en tu equipo
& "C:\wamp64\bin\mysql\mysql8.0.31\bin\mysqldump.exe" -u root laravel_breeze > database/backup/laravel_breeze_backup.sql 
```

> El archivo de respaldo se encuentra en: `database/backup/laravel_breeze_backup.sql`

---

## 📁 Estructura del Proyecto

```
├── app/
│   ├── Http/Controllers/Auth/        # Controladores de autenticación (Breeze)
│   └── Models/
│       └── User.php                  # Modelo del usuario (Eloquent)
├── resources/
│   └── views/
│       ├── auth/                     # Vistas: login, registro, contraseña
│       └── dashboard.blade.php       # Vista del dashboard protegido
├── routes/
│   ├── web.php                       # Rutas principales
│   └── auth.php                      # Rutas de autenticación (Breeze)
├── database/
│   ├── migrations/                   # Migraciones de tablas
│   └── backup/
│       └── laravel_breeze_backup.sql # Respaldo de la base de datos
└── .env.example                      # Plantilla del archivo de entorno
```

---

## 🔐 Funcionalidades

- **Registro de usuarios** — `/register`
- **Inicio de sesión** — `/login`
- **Cierre de sesión**
- **Dashboard protegido** — redirige a `/login` si no hay sesión activa

---

## 🖼️ Resultado del Laboratorio

> _Captura de pantalla del sistema funcionando._

![Pantalla Principal](screenshots/principal.png)
![Pantalla de Registro](screenshots/register.png)
![Dashboard Principal](screenshots/dashboard.png)
![Perfil de Usuario](screenshots/profile1.png)
![Perfil de Usuario](screenshots/profile2.png)
![Pantalla de Login](screenshots/login.png)

---

## ⚠️ Dificultades y Soluciones

### 1. Conflicto de versión de PHP al instalar Composer

Al instalar **Composer**, el instalador detectó y configuró automáticamente una versión antigua del **PHP CLI** del sistema, en lugar de la versión más reciente instalada con WampServer. Esto causó errores al intentar crear un proyecto con la última versión de Laravel, ya que los requisitos mínimos de PHP no se cumplían.

**Solución:** Se actualizó la variable de entorno `PATH` en Windows para que apuntara al directorio correcto de PHP (el provisto por WampServer), asegurando que tanto Composer como la terminal usaran la versión `8.4.15`. Se verificó el cambio con:

```bash
php --version
# PHP 8.4.15 (cli)
```

### 2. Elección de Laravel Breeze en lugar de Laravel UI

Se evaluó el uso de **Laravel UI** como alternativa para el sistema de autenticación, sin embargo, se decidió utilizar **Laravel Breeze** debido a su mayor facilidad de instalación, su integración nativa con Vite y Tailwind CSS, y su documentación más actualizada para las versiones recientes de Laravel.

---

## 📚 Referencias

Recursos que sirvieron de apoyo para la realización del laboratorio:

1. [Laravel Breeze — Repositorio oficial](https://github.com/laravel/breeze)
2. [Stack Overflow — Problems on installing Laravel Composer dependencies](https://stackoverflow.com/questions/56244968/problems-on-installing-laravel-composer-dependencies)
3. [Laravel Docs — Artisan Console](https://laravel.com/docs/13.x/artisan)

---

---

<div align="center">

**Este laboratorio ha sido desarrollado por el estudiante de la Universidad Tecnológica de Panamá:**

| | |
|---|---|
| **Nombre** | Erick Hou |
| **Correo** | erick.hou@utp.ac.pa |
| **Curso** | Desarrollo de Software VII |
| **Instructor** | Irina Fong |
| **Fecha de ejecución** | 13 de abril de 2026 |

![UTP](https://img.shields.io/badge/Universidad_Tecnológica_de_Panamá-003087?style=for-the-badge)

</div>
