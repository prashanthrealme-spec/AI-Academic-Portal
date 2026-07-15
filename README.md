# SMS Working Project

A Django-based School Management System for managing users, students, teachers, parents, classes, exams, attendance, messaging, and administration.

## Project Overview

This project is built with Django 5.2.5 and includes the following core apps:

- `accountsApp` — custom user model, authentication, home page
- `studentsApp` — student management
- `teachersApp` — teacher management
- `parentsApp` — parent management
- `classesApp` — class and section management
- `examsApp` — exam scheduling and management
- `attendanceApp` — attendance recording and reporting
- `messagingApp` — internal messaging functionality

Additional integrations:

- `django-jazzmin` for an improved admin theme
- `whitenoise` for static file serving
- `social_django` for social auth support
- `python-decouple` for environment configuration

## Requirements

- Python 3.11+ (recommended)
- Django 5.2.5
- MySQL database support via `mysqlclient`
- Other dependencies listed in `requirements.txt`

## Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd SMS_Working_project
   ```

2. Create and activate a Python virtual environment:

   ```bash
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Configuration

The project uses `managementProject/settings.py` and optionally reads environment values through `python-decouple`.

### Recommended `.env` variables

Create a `.env` file in the project root with values like:

```env
SECRET_KEY=your_secret_key_here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
DEFAULT_FROM_EMAIL=School Management <no-reply@example.com>
EMAIL_HOST=
EMAIL_PORT=587
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
EMAIL_USE_TLS=True
```

### Database

Current default database settings use MySQL with these values:

- NAME: `sms_working`
- USER: `root`
- PASSWORD: `Prashanth@3345`
- HOST: `localhost`
- PORT: `3306`

Update `managementProject/settings.py` with your own database credentials or configure the database manually before running migrations.

## Setup

Run database migrations and create an admin user:

```bash
python manage.py migrate
python manage.py createsuperuser
```

## Running the Project

Start the development server:

```bash
python manage.py runserver
```

Then open:

- http://127.0.0.1:8000/ for the site
- http://127.0.0.1:8000/admin/ for the admin panel

## Static and Media Files

- Static files are served from the `static/` directory.
- Collected static output is placed in `staticfiles/`.
- Uploaded media files are stored in `media/`.

For production, run:

```bash
python manage.py collectstatic
```

## Notes

- The project uses a custom user model: `AUTH_USER_MODEL = 'accountsApp.User'`.
- The admin theme is powered by `django-jazzmin`.
- `whitenoise` is configured for static file hosting.
- In development, `MEDIA_URL` is served when `DEBUG=True`.

## Useful Commands

- `python manage.py runserver`
- `python manage.py migrate`
- `python manage.py createsuperuser`
- `python manage.py collectstatic`
- `python manage.py shell`

## License

Add your own license information here.
