# Copilot Instructions for LanguaTale

## Project Architecture
- **LanguaTale** is a Django web application for story-based language learning.
- Main Django app is in `languatale/languatale/`.
- Key directories:
  - `languatale/languatale/`: Django project root (settings, urls, wsgi, asgi, etc.)
  - `languatale/languatale/templates/`: HTML templates for views
  - `languatale/languatale/static/`: Project-specific static files (CSS, JS)
  - `languatale/languatale/test/`: Project tests (see `tests.py`)
  - `languatale/languatale/migrations/`: Django migration files
  - `languatale/languatale/models.py`: Core data models (e.g., Story)
  - `languatale/languatale/views.py`: Main view logic

## Developer Workflows
- **Run the app:**
  - From project root, run:
    ```bash
    cd languatale/languatale
    python manage.py runserver
    ```
- **Database:**
  - SQLite DB at `languatale/languatale/db.sqlite3`
  - Migrations in `languatale/languatale/migrations/`
- **Static files:**
  - Place static assets in `languatale/languatale/static/`
  - Collected static files appear in `languatale/languatale/staticfiles/` (for deployment)
- **Templates:**
  - All HTML templates in `languatale/languatale/templates/`
- **Testing:**
  - Tests are in `languatale/languatale/test/tests.py`
  - Run with:
    ```bash
    python manage.py test test
    ```

## Project Conventions & Patterns
- **App structure:**
  - Double `languatale` folder is intentional (Django project inside a repo folder)
- **Model/view patterns:**
  - Models in `models.py`, forms in `forms.py`, views in `views.py`
  - Use Django's class-based and function-based views as appropriate
- **User flows:**
  - User authentication, story selection, and story play are handled via dedicated views and templates
- **Language support:**
  - Stories support multiple languages (see `Story` model and related logic)

## Integration Points
- No external APIs or services are required for core functionality
- All dependencies are standard Django and Python libraries

## Examples
- To add a new story, update the `Story` model and create a migration
- To add a new template, place it in `templates/` and reference it in a view

---
For more details, see `README.md` and code in `languatale/languatale/`.
