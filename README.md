# Full-Stack Flask Blog Application

A modular **Flask 3** and **SQLite** blog web application following the **Flask Application Factory** pattern, featuring session-based user authentication, post CRUD operations, full-text keyword search, media upload support, Bootstrap modal error alerts, and an automated **pytest** test suite.

---

## How It Was Built & Architecture

- **Application Factory (`flaskr/__init__.py`):** Configures environment settings, registers database teardown hooks, and wires modular Blueprints (`auth` and `blog`).
- **Authentication Blueprint (`flaskr/auth.py`):** Implements user registration, salted password hashing (`werkzeug.security`), login/logout sessions, and `@login_required` route protection.
- **Blog & Search Blueprint (`flaskr/blog.py`):** Handles post creation, ownership-checked editing/deletion, media uploads (`flaskr/media_uploads/`), and keyword search across post titles and bodies.
- **Database Layer (`flaskr/db.py`, `flaskr/schema.sql`):** Uses Python's `sqlite3` with custom CLI initialization (`flask --app flaskr init-db`) and relational foreign-key mapping between users and posts.
- **Frontend & Testing:** Server-rendered **Jinja2** templates styled with CSS & **Bootstrap** modal feedback, paired with unit/integration tests under `tests/` (`test_factory.py`, `test_db.py`, `test_auth.py`, `test_blog.py`).

---

## Tech Stack

- **Backend:** Python 3.11, Flask 3.0.2, Werkzeug 3.0.1, Jinja2 3.1.3
- **Database:** SQLite3
- **Frontend:** HTML5, CSS3, Bootstrap
- **Packaging & Testing:** `pyproject.toml`, `pytest`

---

## Running Locally

```bash
# 1. Install dependencies and package in editable mode
pip install -r requirements.txt
pip install -e .

# 2. Initialize the SQLite database (re-run if schema.sql changes)
flask --app flaskr init-db

# 3. Start the Flask development server
flask --app flaskr run
```

To run the test suite:
```bash
pytest
```