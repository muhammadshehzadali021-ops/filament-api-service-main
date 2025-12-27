
# Filament API Service

A Laravel Filament API service project that exposes **RESTful APIs for Filament resources**, making it easy to use Filament as a backend for mobile apps, frontend frameworks, or third-party integrations.

## 🚀 Features

- Auto-generated REST APIs for Filament resources
- Authentication support (token / sanctum / bearer)
- Filtering, sorting, and pagination
- Clean and scalable API architecture
- Easy integration with frontend or mobile apps

## 🛠️ Tech Stack

- PHP (Laravel)
- Filament Admin Panel
- Filament API Service
- Laravel Sanctum (or similar auth)
- MySQL / PostgreSQL

## 📦 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/muhammadshehzadali021-ops/filament-api-service-main.git
````

2. Navigate to the project directory:

   ```bash
   cd filament-api-service-main
   ```
3. Install dependencies:

   ```bash
   composer install
   ```
4. Copy environment file:

   ```bash
   cp .env.example .env
   ```
5. Generate application key:

   ```bash
   php artisan key:generate
   ```
6. Configure database credentials in `.env`
7. Run migrations:

   ```bash
   php artisan migrate
   ```

## 🔐 Authentication Setup

If using Laravel Sanctum:

```bash
composer require laravel/sanctum
php artisan sanctum:install
php artisan migrate
```

Add middleware for API routes as required.

## 🚀 Running the Project

```bash
php artisan serve
```

Admin panel:

```
http://localhost:8000/admin
```

API base URL:

```
http://localhost:8000/api
```

## 📌 Usage

* Create Filament resources as usual
* APIs are automatically exposed for those resources
* Use the APIs in:

  * React / Vue / Next.js apps
  * Mobile apps (React Native, Flutter)
  * Third-party services

## 📂 Project Structure

```
app/
├── Filament/
│   ├── Resources/
│   └── Pages/
├── Http/
│   └── Controllers/
├── Models/
```

## 🤝 Contributing

Contributions are welcome!
Feel free to open issues or submit pull requests.

## 📄 License

This project is licensed under the **MIT License**.

```
