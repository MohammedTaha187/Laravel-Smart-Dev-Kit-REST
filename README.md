# Laravel Smart Dev Kit

A CRUD generator for Laravel that produces a complete feature in one command: model, migration, DTO, service interface and implementation, repository interface and implementation, policy, API resource and Pest test, laid out in a strict clean-architecture structure.

This is not published on Packagist. Clone the repository and use it as the starting point for a project; the generator package itself lives in `packages/muhammad/easy-dev`.

## Architecture

```mermaid
graph TD
    A[Request] --> B[Controller]
    B --> C[DTO - Spatie Data]
    C --> D[Service Interface]
    D --> E[Service Implementation]
    E --> F[Repository Interface]
    F --> G[Repository Implementation]
    G --> H[Model]
    H --> I[API Resource]
```

## What it generates

- **A full CRUD stack** from one command: model, migration, controller, DTO, service, repository, policy and Pest test.
- **Validation rules read from the database schema**, so generated DTOs match the columns that exist.
- **Relationships detected from foreign keys**, written as `belongsTo` and `hasMany` on the model.
- **UUID primary keys handled**, including the `HasUuids` trait and string type hints in the service and repository signatures.
- **Module support** through `nwidart/laravel-modules`, including migrations and factories inside the module directory.

## Getting started

```bash
git clone https://github.com/MohammedTaha187/Laravel-Smart-Dev-Kit-REST.git
cd Laravel-Smart-Dev-Kit-REST
composer run setup
```

`composer run setup` installs PHP and npm dependencies, copies the environment file, generates the application key, migrates and builds assets. The manual equivalent is in the repository if you prefer to run the steps yourself.

## Usage

```bash
# Generate a full feature for a Product model inside a module
php artisan smart:crud Product --module=Ecommerce

# Rebuild validation, DTO properties and relationships from the live schema
php artisan smart:from-migration products --module=Ecommerce --force

# Sync relationships for every existing model
php artisan smart:sync-relations
```

## Testing

```bash
php artisan test
```

## Author

Mohammed Taha, backend developer, Cairo.
