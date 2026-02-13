# 🚀 Laravel Docker Setup (Without Sail)

## 📌 Project Overview

This project runs Laravel inside Docker using:

- PHP 8.2 (FPM)
- Nginx
- MySQL 8
- Docker Compose

No Laravel Sail is used. Everything is manually configured.

---

## 🛠 Requirements

Make sure the following are installed:

- Docker
- Docker Compose (v2+)

Check versions:

```bash
docker --version
docker compose version
```

---

## 📂 Docker Structure

```
docker/
 ├── nginx/
 │     └── default.conf
 └── php/
       └── Dockerfile

docker-compose.yml
```

---

## 🚀 How To Run The Project

### 1️⃣ Clone Repository

```bash
git clone <your-repository-url>
cd <project-folder>
```

---

### 2️⃣ Build & Start Containers

```bash
docker compose up -d --build
```

Check running containers:

```bash
docker ps
```

You should see:

- laravel_app  
- laravel_nginx  
- laravel_mysql  

---

### 3️⃣ Install Laravel Dependencies

Run inside container:

```bash
docker compose exec app composer install
```

---

### 4️⃣ Setup Environment File

If `.env` does not exist:

```bash
cp .env.example .env
```

Update database configuration inside `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=root
```

<b>Important:</b>  
Do NOT use <code>localhost</code> as <code>DB_HOST</code>.  
Use <code>mysql</code> (Docker service name).

---

### 5️⃣ Generate Application Key

```bash
docker compose exec app php artisan key:generate
```

---

### 6️⃣ Run Database Migrations

```bash
docker compose exec app php artisan migrate
```

---

## 🌐 Access The Application

Open in browser:

```
http://localhost:8000
```

---

## 🧰 Useful Commands

### Enter Container Shell

```bash
docker compose exec app bash
```

Inside container you can run:

```bash
php artisan make:model Product -mcr
php artisan migrate
```

---

### Create Controller

```bash
docker compose exec app php artisan make:controller UserController
```

---

### Create Model + Migration + Controller

```bash
docker compose exec app php artisan make:model Product -mcr
```

---

### View Logs

```bash
docker compose logs
```

Specific service:

```bash
docker compose logs app
docker compose logs nginx
docker compose logs mysql
```

---

### Stop Containers

```bash
docker compose down
```

---

### Stop & Remove Database Volume (Reset Database)

```bash
docker compose down -v
```

<b>Warning:</b> This deletes all database data.

---

## ⚠️ Common Mistakes

- Using <code>localhost</code> as DB_HOST
- Running <code>php artisan</code> outside container
- Forgetting <code>composer install</code>
- Not rebuilding after changing Dockerfile

---

## 🔄 Rebuild Containers

If you modify Dockerfile:

```bash
docker compose down
docker compose up -d --build
```

---

## 📌 Notes

- All Laravel commands must run inside the container.
- Do not mix host PHP with container PHP.
- Database runs inside Docker.
- Use service names for internal communication.

---

## 👨‍💻 Development Workflow

1. Start containers  
2. Enter container  
3. Run artisan commands  
4. Develop normally  
5. Commit code  

---

