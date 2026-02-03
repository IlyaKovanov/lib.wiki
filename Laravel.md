## Documentation
[laravel 12](https://laravel.com/docs/12.x)


## Create project
```bash
# PHP (версия 8.1 или выше)
php --version

# Composer
composer --version

# Node.js и npm (для фронтенда)
node --version
npm --version

# База данных (MySQL/PostgreSQL/SQLite)
mysql --version

composer create-project laravel/laravel my-project
# composer global require laravel/installer (laravel 12)
cd my-project
```

## Migrate
```bash
php artisan migrate
```

## Create controller
```bash
php artisan make:BlogController
```
## Create migration with model
```bash
php artisan make:model Post -m
```