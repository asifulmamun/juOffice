# Architecture

## Stack

- PHP 8.1+, Laravel 10 (`laravel/framework` 10.48.9 in `composer.lock`), Sanctum 3, Tinker.
- Laravel Breeze (Blade) for auth UI; Tailwind CSS 3, `@tailwindcss/forms`, Alpine.js 3; built with Vite 4 (`laravel-vite-plugin`).
- MySQL by default (`.env.example`); file sessions and cache; sync queue.

## Request flow

1. Web server points to `public/` (or, on cPanel, the root `.htaccess` from `.htaccess.example` rewrites everything into `public/`).
2. `public/index.php` boots the app (`bootstrap/app.php`), `app/Http/Kernel.php` runs the `web` middleware group (sessions, CSRF, cookie encryption).
3. Routes:
   - `routes/web.php`: `/` (welcome), `/dashboard` (Breeze dashboard, `auth` + `verified`), `/profile` (GET/PATCH/DELETE, `auth`), `/user/dashboard` (`UserController@index`, name `user.dashboard`).
   - `routes/auth.php`: Breeze guest routes (register, login, forgot/reset password) and auth routes (verify email, confirm password, update password, logout).
   - `routes/api.php`: `/api/user` behind `auth:sanctum` (Laravel default).
4. Controllers render Blade views in `resources/views`.

## Auth

- Session guard `web`, `users` table, Eloquent `App\Models\User` (`name`, `email`, `password` fillable).
- After login, users go to `RouteServiceProvider::HOME` = `/dashboard`.
- `users.role` exists (migration `2024_04_30_043203`) but no code reads it yet; no role middleware or policies.

## Views and layouts

- `layouts/app.blade.php` + `layouts/navigation.blade.php`: logged-in pages (Blade component `<x-app-layout>`).
- `layouts/guest.blade.php`: auth pages (`<x-guest-layout>`).
- `layouts/users/dashboard.blade.php`: started layout for the `/user` area, not wired up.
- Shared UI pieces in `resources/views/components/`.

## Assets

`resources/css/app.css` and `resources/js/app.js` → `npm run build` → `public/build/` (committed, read through `public/build/manifest.json`).

## Data

Migrations: `users` (+ `role`), `password_reset_tokens`, `failed_jobs`, `personal_access_tokens`. No seed data.
