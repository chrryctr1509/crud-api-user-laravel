# CRUD API User - Laravel

A RESTful API for user management built with Laravel.

## Tech Stack
- PHP / Laravel
- MySQL
- RESTful API

## Features
- User CRUD operations
- Authentication with Laravel Sanctum
- API Resource responses

## Setup
```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/users | Get all users |
| POST | /api/users | Create user |
| PUT | /api/users/{id} | Update user |
| DELETE | /api/users/{id} | Delete user |
