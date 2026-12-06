# Photo Gallery 📸

A web-based photo gallery application developed using Laravel and MariaDB. This project provides a platform to manage photo collections and product information, with user authentication and database integration.

## 🔗 Project Link

- **Live Website:** [Photo Gallery](https://photo-gallery-web-steel.vercel.app)

## 📖 About the Project

Photo Gallery is a web application built with Laravel that allows users to access a photo gallery and manage product information. The application includes authentication features, photo collection pages, and product management functionality.

This project focuses on implementing Laravel's MVC architecture, database relationships, routing, and CRUD operations to build a functional web application.

## ✨ Key Features

- **User Authentication:** Login and registration pages for user access.
- **Photo Gallery:** View and access photo collections.
- **Photo Management:** Add photos to the gallery.
- **Product Management:** View, add, edit, and delete product information.
- **Database Integration:** Store and manage application data using MariaDB.
- **Access Control:** Restrict certain product management actions to authenticated users.

## 🛠️ Tech Stack

| Technology | Description |
|---|---|
| Laravel | Backend web application framework |
| PHP | Main programming language |
| MariaDB | Relational database management system |
| MySQL | Database query language |
| HTML5 | Web page structure |
| CSS3 | Web page styling |
| Blade | Laravel templating engine |

## 🏗️ System Architecture

The application follows the Model-View-Controller (MVC) architecture provided by Laravel.

```text
User
  │
  ▼
Routes (web.php)
  │
  ▼
Controllers
  │
  ├── PhotoController
  │
  └── ProductController
  │
  ▼
Models
  │
  ▼
MariaDB Database
  │
  ▼
Blade Views
  │
  ▼
User Interface
```

## 📁 Project Structure

```text
Photo-Gallery/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       ├── PhotoController.php
│   │       └── ProductController.php
│   └── Models/
├── database/
│   ├── migrations/
│   └── photo_gallery.sql
├── public/
├── resources/
│   └── views/
├── routes/
│   └── web.php
├── storage/
├── .env.example
├── artisan
├── composer.json
└── README.md
```

## 🚀 Installation

To run this project locally, follow these steps:

1. Clone the repository:

   ```bash
   git clone https://github.com/sannzy/Photo-Gallery-Website.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Photo-Gallery
   ```

3. Install PHP dependencies:

   ```bash
   composer install
   ```

4. Create your environment file:

   ```bash
   cp .env.example .env
   ```

5. Generate the application key:

   ```bash
   php artisan key:generate
   ```

6. Configure your database connection in the `.env` file:

   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=photo_gallery
   DB_USERNAME=root
   DB_PASSWORD=
   ```

7. Run database migrations:

   ```bash
   php artisan migrate
   ```

8. Start the Laravel development server:

   ```bash
   php artisan serve
   ```

9. Open the application in your browser:

   ```text
   http://127.0.0.1:8000
   ```

## 🎯 Project Goals

- Build a web-based photo gallery application using Laravel.
- Implement user authentication.
- Apply CRUD operations for product management.
- Integrate Laravel with a MariaDB database.
- Understand and implement the MVC architecture.

## 🎓 Project Information

| Information | Details |
|---|---|
| Project Name | Photo Gallery |
| Project Type | Web Application |
| Framework | Laravel |
| Database | MySQL |
| Developer | Sanly |

---

<p align="center">
  <strong>Photo Gallery — Organize and Manage Your Collections.</strong>
</p>

