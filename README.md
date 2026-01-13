# Python + Django CRUD Book Inventory Web Application
A simple FULL CRUD (Create, Read, Update, Delete) web application built with Python and Django.


This project was created to demonstrate:
- Django class-based generic views
- Model creation and migrations
- URL routing with app-specific 'urls.py'
- Basic Bootstrap-styled templates
- Virtual environment setup

# Run Program
python manage.py runserver

# URL Address
http://127.0.0.1:8000/books/

# Features
- List all books in a table
- View individual book details
- Add a new book
- Edit an existing book
- Delete a book (with confirmation)
- Responsive design using Bootstrap 5

# Tech Stack
- BACKEND: Django 5.x / 6.x (class-based generic views)
- DATABASE: SQLite (default, no setup required)
- FRONTEND: HTML + Bootstrap 5 (via CDN)
- PYTHON: 3.10+ (recommended 3.12+)
- TOOLS: pip + venv

# Project Structure
django-books-crud/
├── library/                # Main Django project
│   ├── init.py
│   ├── settings.py
│   ├── urls.py             # Main URL router (includes app URLs)
│   ├── asgi.py
│   └── wsgi.py
├── books/                  # The actual app
│   ├── init.py
│   ├── admin.py
│   ├── apps.py
│   ├── migrations/
│   ├── models.py           # Book model
│   ├── tests.py
│   ├── urls.py             # App-specific URLs
│   └── views.py            # CRUD views
├── books/templates/books/  # All HTML templates
│   ├── base.html
│   ├── book_list.html
│   ├── book_detail.html
│   ├── book_form.html
│   └── book_confirm_delete.html
├── db.sqlite3              # SQLite database (created on first migrate)
├── manage.py
├── venv/                   # Virtual environment (git ignored)
└── README.md

# Quick Start (Local Development)

# 1. Prerequisites
- Python 3.10+ installed
- Visual Studio Code with Python extension + Pylance

# 2. Setup
- Clone or navigate to project folder: cd django-books-crud
- Create and activate virtual environment: python -m venv venv
- Windows: venv\Scripts\activate
- MacOS / Linux: source venv/bin/activate
- Install Django: pip install django

# 3. Run Migrations and Start Server
- Apply database migrations (creates tables)
    python manage.py makemigrations
    python manage.py migrate
- Start the development server
    python manage.py runserver
- Open your browser and go to:
    -> http://127.0.0.1:8000/books/

# 4. Using the App
- Homepage: List of all books (empty at first)
- +Add New Book -> Create Form
- Click Book Title -> Detailed View
- Edit / Delete Buttons on List and Detail Pages

# Useful Commands
1. Create superuser (admin) -> python manage.py createsuperuser
2. Access admin panel -> http://127.0.0.1:8000/admin/
3. Run shell with models loaded -> python manage.py shell
4. Clear database -> Delete db.sqlite3 + re-migrate

# Next Steps / Possible Improvements
- User authentication (login required to CRUD)
- Search and Filtering List of Books
- Pagination for Large Lists
- Image upload for Book Covers
- Better Form Validation and Error Messages
- Deploy to Railway, Render, Fly.io, or Heroku
- Add tests (python manage.py test)
- Switch to PostgreSQL for Production

# Created By
Matt Hartstein
