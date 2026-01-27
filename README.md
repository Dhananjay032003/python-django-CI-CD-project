# Python Django CI/CD Project  
## Employee Management System

This project is a **Django-based Employee Management System** developed to demonstrate **backend development skills, MVC architecture, authentication, CRUD operations, and CI/CD deployment readiness**.

The application allows authenticated users to manage employee records and is structured for **automated deployment using CI/CD pipelines** such as **AWS CodeDeploy, GitHub Actions, or Jenkins**.

---

## 🎯 Project Objective

The main goal of this project is to:

- Build a real-world Django application
- Implement complete CRUD functionality
- Understand Django project & app structure
- Practice authentication and template rendering
- Prepare a project suitable for **DevOps & CI/CD interviews**
- Demonstrate deployment automation concepts

---

## 🚀 Application Features

### 🔐 Authentication
- User Login
- User Creation (Register)
- Admin access via Django Admin Panel

### 👨‍💼 Employee Management (CRUD)
- Create employee records
- Read/View employee details
- Update employee information
- Delete employees with confirmation page

### 🖥️ UI & Templates
- Clean HTML templates using Django Template Engine
- Central layout template
- Custom 404 error page

### ⚙️ Backend
- Django Models for employee data
- Django Forms for validation
- Function-based views
- URL routing using `urls.py`

### 📦 DevOps / CI-CD
- `appspec.yml` for AWS CodeDeploy
- `scripts/` directory for deployment automation
- Ready for integration with CI/CD tools

---

## 🛠️ Technology Stack

| Layer | Technology |
|------|-----------|
| Language | Python |
| Framework | Django |
| Frontend | HTML, Django Templates |
| Database | SQLite3 |
| Web Server | Django Development Server |
| CI/CD | AWS CodeDeploy, GitHub Actions |
| OS Support | Linux, Windows |

---

## 🏗️ Project Architecture

This project follows Django’s **MTV (Model–Template–View)** architecture:

- **Model** → Defines database schema
- **Template** → UI and frontend logic
- **View** → Business logic and request handling

---

## 📁 Directory Structure (Explained)

```text
python-django-CI-CD-project/
│
├── employee_app/              # Main Django application
│   ├── migrations/            # Database migrations
│   ├── admin.py               # Admin panel configuration
│   ├── apps.py                # App configuration
│   ├── forms.py               # Django forms
│   ├── models.py              # Database models
│   ├── urls.py                # App-level URLs
│   ├── views.py               # Business logic
│
├── employee_pro/              # Project configuration
│   ├── settings.py            # Global settings
│   ├── urls.py                # Root URL configuration
│   ├── asgi.py                # ASGI config
│   ├── wsgi.py                # WSGI config
│
├── templates/                 # HTML templates
│   ├── employee_app/
│   │   ├── employee_create.html
│   │   ├── employee_list.html
│   │   ├── employee_update.html
│   │   ├── employee_confirm_delete.html
│   │   ├── login.html
│   │   └── user_create.html
│   ├── layout.html
│   └── custom404.html
│
├── scripts/                   # Deployment scripts
├── appspec.yml                # AWS CodeDeploy config
├── db.sqlite3                 # SQLite database
├── manage.py                  # Django management file
├── requirements.txt           # Python dependencies
└── README.md
