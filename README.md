# Blog Website

This is a Laravel-based blog website project.

## Project Structure

-   **app/**: Application core (controllers, models, middleware, etc.)
-   **bootstrap/**: Application bootstrapping.
-   **config/**: Configuration files.
-   **database/**: Migrations, seeders, factories.
-   **public/**: Publicly accessible files (entry point, assets).
-   **resources/**: Views, CSS, JS.
-   **routes/**: Route definitions.
-   **storage/**: Cache, logs, sessions, etc.
-   **tests/**: Unit and feature tests.

## Getting Started

1. **Install dependencies**
    - PHP: `composer install`
2. **Environment setup**
    - Copy `.env.example` to `.env` and configure your environment variables.
3. **Generate application key**
    - `php artisan key:generate`
4. **Run migrations**
    - `php artisan migrate`
5. **Start development server**
    - `php artisan serve`
