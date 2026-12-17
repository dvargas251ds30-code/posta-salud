<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

In addition, [Laracasts](https://laracasts.com) contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

You can also watch bite-sized lessons with real-world projects on [Laravel Learn](https://laravel.com/learn), where you will be guided through building a Laravel application from scratch while learning PHP fundamentals.

## Agentic Development

Laravel's predictable structure and conventions make it ideal for AI coding agents like Claude Code, Cursor, and GitHub Copilot. Install [Laravel Boost](https://laravel.com/docs/ai) to supercharge your AI workflow:

```bash
composer require laravel/boost --dev

php artisan boost:install
```

Boost provides your agent 15+ tools and skills that help agents build Laravel applications while following best practices.

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

# Sistema web de la Posta de Salud Comunitaria

Proyecto integrador de DSI406 Tecnología Backend (Laravel + PostgreSQL).

## Requisitos
- PHP 8.3 o superior con pdo_pgsql
- Composer 2 y PostgreSQL

## Instalación
1. git clone https://github.com/TU-USUARIO/posta-salud.git
2. cd posta-salud
3. composer install
4. copy .env.example .env (123456)
5. php artisan key:generate
6. Crear la base de datos posta_salud en PostgreSQL
7. php artisan migrate
8. php artisan serve

Autor: Daniel Fabricio Vargas Quispe

## Datos de prueba
Comando: php artisan migrate:fresh --seed
 
| Usuario               | Rol             | Contraseña |
|-----------------------|-----------------|------------|
| admin@posta.test      | administrador   | password   |
| medico@posta.test     | personal_medico | password   |
| recepcion@posta.test  | recepcion       | password   |

# Sistema web de la Posta de Salud Comunitaria

Proyecto integrador de **DSI406 · Tecnología Backend** (Laravel + PostgreSQL), desarrollado en el IES Público Túpac Amaru.

## Requisitos
- PHP 8.3 o superior con `pdo_pgsql` y `pgsql`
- Composer 2 y PostgreSQL
- Zona horaria configurada en `APP_TIMEZONE=America/Lima`

## Instalación
1. `git clone https://github.com/TU-USUARIO/posta-salud.git`
2. `cd posta-salud`
3. `composer install`
4. `copy .env.example .env` (y completar `DB_PASSWORD` y `APP_TIMEZONE=America/Lima`)
5. `php artisan key:generate`
6. Crear la base de datos `posta_salud` en PostgreSQL
7. `php artisan config:clear`
8. `php artisan migrate:fresh --seed`
9. `php artisan serve`

## Módulo Citas · Permisos por rol (Guía 06)

| Acción | Administrador | Personal médico | Recepción | Requerimientos |
| :--- | :---: | :---: | :---: | :--- |
| Ver citas (listado y ficha) | ✔ todas | ✔ solo las suyas | ✔ todas | RF13 |
| Programar y editar citas | ✔ | ✖ | ✔ | RF10, RN02–RN04, RN06 |
| Confirmar o cancelar | ✔ | ✔ solo las suyas | ✔ | RF12 |
| Consultar la agenda del día | ✔ cualquier profesional | ✔ la suya | ✔ cualquier profesional | RF13 |

## Reglas de negocio implementadas (Módulo Citas)
- **RN02 (Duración y no cruce de horarios):** Cada cita dura 30 minutos (`DURACION_MINUTOS = 30`). El sistema rechaza cruces de horario tanto para el profesional como para el paciente usando desigualdades estrictas (`fecha_hora < $fin` y `fecha_hora_fin > $inicio`), excluyendo citas canceladas y excluyendo la propia cita al editar (`whereKeyNot`).
- **RN03 (Nada en el pasado):** No se permite programar ni reagendar citas en una fecha u hora pasada respecto a `now()` en `America/Lima`.
- **RN04 (Solo profesionales activos):** El personal médico inactivo no aparece para nuevas asignaciones y es rechazado en servidor si se intenta asignar.
- **RN06 (Cita cerrada, cita bloqueada):** Las citas en estado `atendida` o `cancelada` no se pueden editar ni cambiar a otro estado desde la gestión de citas.

Autor: TU NOMBRE COMPLETO