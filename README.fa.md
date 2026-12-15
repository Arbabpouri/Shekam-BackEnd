[English](README.md) · 🌐 **فارسی**

# Shekam-BackEnd

بک‌اند جنگو (Django) برای مدیریت غذا و برنامه‌ریزی رزرو وعده‌های غذایی هفتگی و روزانه با پشتیبانی از تقویم شمسی (جلالی) و پنل مدیریت سفارشی.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.1.3-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django%20REST%20Framework-Enabled-A30000)

## امکانات

- **مدیریت غذا و منو (`food_app`)**:
  - مدیریت غذاها (`FoodModel`) همراه با امتیاز (۰ تا ۵)، نوع و قیمت غذا (`FoodTypeModel`)، وعده‌های غذایی (`FoodPromiseModel`)، مخلفات (`SideDishesModel`) و نوشیدنی‌ها (`DrinkModel`).
  - نمایش سفارشی و قابلیت جستجو در پنل ادمین جنگو برای تمامی مدل‌های غذا.
- **برنامه‌ریزی و رزرو وعده‌ها (`reservation_app`)**:
  - برنامه غذایی هفتگی (`WeekMealPlanModel`) بر اساس تقویم شمسی (`jdatetime`) با جلوگیری از ثبت هفته تکراری در یک سال.
  - برنامه غذایی روزانه (`DailyMealPlanModel`) برای اتصال روزهای هفته (`شنبه` تا `جمعه`)، زمان وعده غذایی، غذا و برنامه هفتگی.
- **مدل کاربر سفارشی (`user_app`)**:
  - تعریف مدل `CustomUser` بر پایه `AbstractUser` و تنظیم آن از طریق `AUTH_USER_MODEL = "user_app.CustomUser"`.
- **پنل مدیریت (Admin)**:
  - طراحی‌شده با **Django Jazzmin** و پیکربندی فایل‌های استاتیک تقویم جلالی (`JALALI_SETTINGS`).

## پشته فناوری (Tech Stack)

- **فریم‌ورک**: Django 5.1.3
- **API**: Django REST Framework (`rest_framework`)
- **رابط کاربری ادمین**: Django Jazzmin (`jazzmin`)
- **تقویم**: `jdatetime` (پشتیبانی از تاریخ شمسی/جلالی)
- **پایگاه داده**: SQLite (`db.sqlite3`)

## ساختار پروژه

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

## راه‌اندازی و نصب

۱. **کلون کردن مخزن**:
   ```bash
   git clone https://github.com/Arbabpouri/Shekam-BackEnd.git
   cd Shekam-BackEnd
   ```

۲. **ایجاد و فعال‌سازی محیط مجازی (Virtual Environment)**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # در ویندوز: venv\Scripts\activate
   ```

۳. **نصب وابستگی‌ها**:
   ```bash
   pip install django==5.1.3 djangorestframework django-jazzmin jdatetime
   ```

۴. **اعمال مایگریشن‌های پایگاه داده**:
   ```bash
   cd shekam
   python manage.py migrate
   ```

۵. **ساخت کاربر مدیر (Superuser)** برای دسترسی به پنل ادمین:
   ```bash
   python manage.py createsuperuser
   ```

## پیکربندی

تنظیمات پروژه در فایل `shekam/shekam/settings.py` قرار دارد:

| تنظیم | مقدار پیش‌فرض | توضیحات |
| :--- | :--- | :--- |
| `DEBUG` | `True` | حالت دیباگ برای توسعه |
| `ALLOWED_HOSTS` | `[]` | هاست‌های مجاز |
| `DATABASES` | SQLite (`shekam/db.sqlite3`) | پایگاه داده پیش‌فرض |
| `AUTH_USER_MODEL` | `"user_app.CustomUser"` | مدل کاربر سفارشی |
| `LANGUAGE_CODE` | `'en-us'` | کد زبان پیش‌فرض جنگو |
| `TIME_ZONE` | `'UTC'` | منطقه زمانی سرور |
| `JALALI_SETTINGS` | فایل‌های استاتیک JS/CSS ادمین | ابزار انتخاب تاریخ جلالی در پنل ادمین |

## نحوه استفاده

سرور توسعه را از داخل پوشه `shekam/` اجرا کنید:

```bash
python manage.py runserver
```

- **پنل ادمین**: برای مدیریت کاربران، غذاها، انواع غذا، مخلفات، نوشیدنی‌ها، وعده‌های غذایی و برنامه‌های هفتگی و روزانه به آدرس `http://127.0.0.1:8000/admin/` مراجعه کنید.
- **مسیرهای API**: کتابخانه Django REST Framework نصب و فایل `user_app/serializers.py` ایجاد شده است، اما ویوها و مسیرهای URL مربوط به API هنوز در `shekam/urls.py` پیاده‌سازی نشده‌اند.
