# MMU Website (Scaffold)

This repository contains a scaffold for a Django-based website for Multimedia University of Kenya (MMU).

Features included in the scaffold:
- Django app with `core` app
- Celery + Redis setup for background tasks
- Example hourly task (`hourly_ping`) that records a timestamp
- Docker Compose for local development with Postgres + Redis
- GitHub Actions workflow for lint/test

Quick start (development):

1. Copy `.env.example` -> `.env` and edit DB/SECRET settings.
2. docker compose up --build
3. Run migrations and create superuser:
   - docker compose run --rm web python manage.py migrate
   - docker compose run --rm web python manage.py createsuperuser
4. Launch periodic task setup (see `core/management`) or add via admin (django-celery-beat)

See `docker-compose.yml` for services and `core/tasks.py` for the hourly task example.

SAML SSO setup: see `saml/README.md` for instructions on configuring Shibboleth/SAML2 IdP metadata and certificate files. After configuring, use `/saml2/login/` to trigger the SSO flow.

Open the site in your browser (after running Docker Compose):

- Local: http://localhost:8000/
- Login: http://localhost:8000/accounts/login/
- SSO login (if configured): http://localhost:8000/saml2/login/

If you want a quick non-docker run for development, you can also create a virtualenv, install requirements and run `python manage.py runserver` — the site will then be at http://localhost:8000/.

