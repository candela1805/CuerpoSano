# CuerpoSano

Sistema web de gestion para gimnasio desarrollado con PHP, MySQL, HTML, CSS y JavaScript. El proyecto permite administrar informacion operativa de un gimnasio, incluyendo clientes, membresias, pagos, usuarios y clases o actividades.

## Objetivo del sistema

El objetivo es construir una aplicacion web academica con enfoque profesional para centralizar la gestion de un gimnasio. El sistema busca organizar datos de socios, membresias, pagos, actividades y usuarios administrativos mediante una base de datos MySQL y modulos web conectados con PHP.

## Tecnologias utilizadas

- PHP
- MySQL
- PDO
- HTML
- CSS
- JavaScript
- XAMPP / Apache para entorno local
- Git y GitHub

## Funcionalidades principales

- Login de usuarios administrativos.
- Registro y gestion de clientes.
- Gestion de membresias.
- Gestion de clases y actividades.
- Registro de pagos.
- Reportes y estadisticas.
- Panel principal de administracion.
- Conexion a base de datos MySQL con PDO.

## Arquitectura / estructura del proyecto

```text
api/          Endpoints PHP para operaciones del sistema.
assets/css/   Estilos por modulo.
assets/js/    Logica frontend por pantalla.
pages/        Vistas HTML/PHP del sistema.
uploads/      Carpeta local para imagenes cargadas por usuarios.
db.php        Configuracion local de conexion a MySQL.
cuerposanodb.sql  Script de base de datos para entorno de practica.
```

Flujo general:

```text
Navegador
  -> HTML/CSS/JavaScript
  -> Endpoints PHP
  -> PDO
  -> MySQL
```

## Como ejecutar el proyecto localmente

### Requisitos

- XAMPP, WAMP o entorno equivalente con Apache y PHP.
- MySQL o MariaDB.
- Navegador web.

### Pasos

1. Clonar el repositorio dentro de la carpeta publica del servidor local, por ejemplo `htdocs`.
2. Crear la base de datos importando el archivo:

```text
cuerposanodb.sql
```

3. Configurar la conexion en `db.php` segun el entorno local.

Ejemplo:

```php
$host = 'localhost';
$db = 'cuerposanodb';
$user = 'YOUR_DB_USER';
$pass = 'YOUR_DB_PASSWORD';
```

4. Iniciar Apache y MySQL.
5. Abrir el proyecto desde el navegador:

```text
http://localhost/CuerpoSano/
```

## Capturas

Pendiente agregar capturas del sistema:

- Login.
- Panel principal.
- Gestion de clientes.
- Gestion de membresias.
- Gestion de clases.
- Pagos o reportes.

Guardar las imagenes sugeridas en:

```text
docs/screenshots/
```

## Estado del proyecto

Proyecto academico en desarrollo, orientado a demostrar gestion CRUD, conexion con base de datos, organizacion por modulos y construccion de interfaces web administrativas.

## Aprendizajes tecnicos

- Conexion segura a MySQL usando PDO.
- Separacion de vistas, estilos, scripts y endpoints.
- Operaciones CRUD sobre entidades de negocio.
- Manejo de sesiones para login.
- Organizacion de un sistema administrativo en PHP.
- Modelado de base de datos para un gimnasio.

## Mejoras futuras

- Separar configuracion sensible en variables de entorno.
- Reemplazar datos demo por fixtures anonimizados.
- Mejorar validaciones del lado servidor y cliente.
- Agregar control de roles y permisos mas detallado.
- Agregar capturas y documentacion de endpoints.
- Limpiar archivos de entorno local que no pertenezcan al producto final.

## Nota de privacidad

Los datos de prueba deben mantenerse anonimizados. No se recomienda subir fotos reales, DNI reales, telefonos reales, direcciones reales ni correos personales. La carpeta `uploads/` esta pensada para uso local y no deberia versionarse con imagenes de usuarios.
