# codveda_auth_app

# Django Authentication App 🔐

A fully functional web application built with Django that includes user registration, login, logout, and a protected dashboard with role detection.

Built as part of my **Codveda Technology** Python Development Internship — Level 3, Task 1.

---

## 🚀 Features

- User registration with built-in form validation
- Secure login and logout with session management
- Protected dashboard using `@login_required` decorator
- Role detection — Admin vs Regular User
- Django admin panel for managing users
- CSRF protection on all forms
- Automatic redirect to login for unauthenticated users

---

## 📸 Demo

**Register Page**
```
Username: benedict
Password: ********
Password confirmation: ********
[Register]
Already have an account? Login
```

**Dashboard Page**
```
Welcome, benedict! 👋
You are logged in successfully.
Role: Regular User
[Logout]
```

**Admin Dashboard**
```
Welcome, b! 👋
You are logged in successfully.
Role: Admin
[Logout]
```

---

## 🛠 Tech Stack

- Python 3.x
- Django 4.2
- SQLite (default Django database)
- HTML/CSS (templates)

---

## ⚙️ How to Run

1. Clone the repository:
```bash
git clone https://github.com/benedictkendima/django-auth-app.git
```

2. Navigate into the project folder:
```bash
cd django-auth-app
```

3. Install dependencies:
```bash
pip install django
```

4. Run migrations:
```bash
python manage.py migrate
```

5. Create a superuser (admin account):
```bash
python manage.py createsuperuser
```

6. Start the server:
```bash
python manage.py runserver
```

7. Open your browser and visit:
```
http://127.0.0.1:8000/accounts/register/   ← Register
http://127.0.0.1:8000/accounts/login/      ← Login
http://127.0.0.1:8000/accounts/dashboard/  ← Dashboard (protected)
http://127.0.0.1:8000/admin/               ← Admin panel
```

---

## 📁 Project Structure

```
django-auth-app/
├── manage.py
├── authapp/
│   ├── settings.py       # Project configuration
│   ├── urls.py           # Main URL routing
│   ├── wsgi.py
│   └── asgi.py
└── accounts/
    ├── views.py          # Register, login, logout, dashboard logic
    ├── urls.py           # Accounts URL routing
    ├── models.py
    ├── admin.py
    └── templates/
        └── accounts/
            ├── register.html
            ├── login.html
            └── dashboard.html
```

---

## 🧠 Concepts Covered

- Django project and app structure
- MTV architecture (Model, Template, View)
- URL routing with `path()` and `include()`
- Function-based views
- GET vs POST request handling
- Django built-in `UserCreationForm` and `AuthenticationForm`
- `login()`, `logout()`, `authenticate()` from `django.contrib.auth`
- `@login_required` decorator for protecting routes
- Django template language — variables, tags, filters
- `{% csrf_token %}` for form security
- `{% url %}` tag for dynamic URL generation
- `render()` and `redirect()` shortcuts
- Django admin panel
- Database migrations with `manage.py migrate`
- Superuser creation with `createsuperuser`
- Session management

---

## 👨‍💻 Author

**Benedict Kendima**
- GitHub: [@benedictkendima](https://github.com/benedictkendima)
- LinkedIn: [benedict-kendima-882b09300](https://linkedin.com/in/benedict-kendima-882b09300)

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).