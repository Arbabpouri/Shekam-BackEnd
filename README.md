🌐 **English** · [فارسی](README.fa.md)

# Shekam-BackEnd

A Django backend for food management and weekly/daily meal reservation planning with Jalali (Persian) calendar support and a customized Django Admin interface.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.1.3-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django%20REST%20Framework-Enabled-A30000)

## Features

- **Food & Menu Management (`food_app`)**:
  - Manage food items (`FoodModel`) with ratings (0–5), food types and prices (`FoodTypeModel`), meal times (`FoodPromiseModel`), side dishes (`SideDishesModel`), and drinks (`DrinkModel`).
  - Custom Django Admin list views and search filters for all food-related models.
- **Meal Planning & Reservations (`reservation_app`)**:
  - Weekly meal plans (`WeekMealPlanModel`) based on the Jalali calendar (`jdatetime`) with duplicate year/week prevention.
  - Daily meal plans (`DailyMealPlanModel`) linking Persian weekdays (`شنبه` through `جمعه`), meal times, foods, and weekly plans.
- **Custom User Model (`user_app`)**:
  - Extends Django's `AbstractUser` via `CustomUser` (`AUTH_USER_MODEL = "user_app.CustomUser"`).
- **Admin Dashboard**:
  - Styled with **Django Jazzmin** and configured with Jalali datepicker static assets (`JALALI_SETTINGS`).

## Tech Stack

- **Framework**: Django 5.1.3
- **API**: Django REST Framework (`rest_framework`)
- **Admin UI**: Django Jazzmin (`jazzmin`)
- **Calendar**: `jdatetime` (Jalali/Persian date support)
- **Database**: SQLite (`db.sqlite3`)

## Project Structure

```text
Shekam-BackEnd/
├── README.md
├── README.fa.md
└── shekam/
    ├── manage.py
    ├── shekam/
    │   ├── settings.py
    │   ├── urls.py
    │   ├── asgi.py
    │   └── wsgi.py
    ├── food_app/
    │   ├── admin.py
    │   ├── models.py
    │   ├── views.py
    │   └── migrations/
    ├── reservation_app/
    │   ├── admin.py
    │   ├── models.py
    │   ├── views.py
    │   └── migrations/
    └── user_app/
        ├── admin.py
        ├── models.py
        ├── serializers.py
        ├── views.py
        └── migrations/
```

## Getting Started

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Arbabpouri/Shekam-BackEnd.git
   cd Shekam-BackEnd
   ```

2. **Create and activate a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install django==5.1.3 djangorestframework django-jazzmin jdatetime
   ```

4. **Apply database migrations**:
   ```bash
   cd shekam
   python manage.py migrate
   ```

5. **Create a superuser** (to access the admin panel):
   ```bash
   python manage.py createsuperuser
   ```

## Configuration

Project settings are defined in `shekam/shekam/settings.py`:

| Setting | Default Value | Description |
| :--- | :--- | :--- |
| `DEBUG` | `True` | Development debug mode |
| `ALLOWED_HOSTS` | `[]` | Allowed hostnames |
| `DATABASES` | SQLite (`shekam/db.sqlite3`) | Default database backend |
| `AUTH_USER_MODEL` | `"user_app.CustomUser"` | Custom user model |
| `LANGUAGE_CODE` | `'en-us'` | Default Django language code |
| `TIME_ZONE` | `'UTC'` | Server time zone |
| `JALALI_SETTINGS` | Admin JS/CSS static files | Jalali datepicker assets for Django Admin |

## Usage

Run the development server from the `shekam/` directory:

```bash
python manage.py runserver
```

- **Admin Panel**: Visit `http://127.0.0.1:8000/admin/` to manage users, foods, food types, side dishes, drinks, meal times, and weekly/daily meal plans.
- **API Endpoints**: Django REST Framework is installed and `user_app/serializers.py` is initialized; API views and URL routes are not yet implemented in `shekam/urls.py`.
