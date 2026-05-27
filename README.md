# Django_EMS_Demo
# Employee Management System (EMS Demo)

A structured Django web application designed for managing employee data, configurations, and media uploads.

---

## 📂 Project Structure

Below is the layout of the project directories and their primary purposes:

```text
EMS_Demo/
│
├── mysite/                  # Project Configuration Directory
│   ├── __init__.py
│   ├── asgi.py              # ASGI configuration for deployment
│   ├── settings.py          # Main project settings & installed apps
│   ├── urls.py              # Root URL routing configurations
│   └── wsgi.py              # WSGI configuration for deployment
│
├── employees/               # Django Application Directory
│   ├── migrations/          # Database migration files
│   ├── __init__.py
│   ├── admin.py             # Admin panel configurations
│   ├── apps.py              # Application-specific configuration
│   ├── models.py            # Database models (Employee data structures)
│   ├── tests.py             # Unit tests
│   ├── urls.py              # Application-specific URL routing
│   └── views.py             # Request handling and logic
│
├── static/                  # Global CSS, JavaScript, and asset files
├── templates/               # HTML UI files
├── media/                   # User-uploaded files (dynamically handled)
├── images/                  # Static image assets
├── manage.py                # Django command-line utility
└── .gitignore               # Files excluded from Git tracking (e.g., env/, db.sqlite3)
```

---

## 🔄 Project Flow & Architecture

The project follows the standard **Django MVT (Model-View-Template)** architecture pattern. Here is how a request moves through your application:

