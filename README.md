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

[ User Browser ]│ (1) Sends HTTP Request (e.g., /employees/)▼[ mysite/urls.py ] ──► [ employees/urls.py ]│ (2) Matches URL pattern and routes to View▼[ employees/views.py ]│├──(3) Interacts with Database ──► [ employees/models.py ]│└──(4) Injects data into Template ──► [ templates/ ]│▼[ User Browser ] (5) Renders finalized HTML response

### Detailed Execution Lifecycle:
1. **Routing:** The user requests a webpage. `mysite/urls.py` intercepts it and passes it down to `employees/urls.py` to target the exact endpoint.
2. **Business Logic:** `views.py` processes the request logic (e.g., fetching a list of employees).
3. **Data Management:** The view calls functions from `models.py` to retrieve data from your backend database safely.
4. **Presentation:** The view takes the raw database info, combines it with the HTML blueprints in `templates/`, and renders static files from `static/`.
5. **Response:** The server returns the compiled webpage straight to the user's browser.

---

## 🚀 Local Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd EMS_Demo
   ```

2. **Set up and activate your virtual environment:**
   ```bash
   source env/bin/activate
   ```

3. **Install required packages:**
   ```bash
   pip install django
   ```

4. **Run migrations to set up the database structure:**
   ```bash
   python manage.py migrate
   ```

5. **Start the local development server:**
   ```bash
   python manage.py runserver
   ```
