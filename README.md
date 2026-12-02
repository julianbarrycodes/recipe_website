# Family Recipe Website

A private web app for collecting and sharing family recipes. Family members sign up, browse and search the recipe collection, rate recipes and leave comments. An admin manages the recipes, including photos.

<img width="1498" height="848" alt="image" src="https://github.com/user-attachments/assets/9d9b2746-046e-4c1b-9f52-aabd8fcb9a74" />

<img width="1498" height="848" alt="image" src="https://github.com/user-attachments/assets/e5873bd7-1cb2-4cb0-8add-4ff5207955b6" />


## Features

- **User accounts:** registration and login with hashed passwords (Flask-Login, Werkzeug)
- **Recipe collection:** browse all recipes with ingredients, instructions and photos
- **Search:** find recipes by name
- **Ratings and comments:** 1–5 star ratings (one per user per recipe) with an average shown on each recipe, plus comments
- **Admin dashboard:** add, edit and delete recipes and upload images, restricted to admin users
- **Admin tools (CLI):** promote a user to admin, back up and restore the database

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask (blueprints) |
| Database | SQLite with SQLAlchemy ORM, migrations via Flask-Migrate (Alembic) |
| Auth | Flask-Login, password hashing with Werkzeug |
| Forms | Flask-WTF / WTForms with CSRF protection |
| Frontend | Jinja templates, Bootstrap 5 |
| Images | Pillow, uploads stored locally |

## Data model

- **User:** username, hashed password, admin flag
- **Recipe:** name, ingredients, instructions, image
- **Rating:** 1–5 stars, unique per user and recipe
- **Comment:** text and timestamp, linked to a user and a recipe

## How it was built

I defined the requirements and data model, then built the app as a rapid-prototyping exercise using AI-assisted development. I structured the application, reviewed and tested the generated code, and debugged and refined it, including security settings such as secure session cookies and admin-only routes.

## Run it locally

```bash
git clone https://github.com/julianbarrycodes/recipe_website.git
cd recipe_website
python -m venv venv
source venv/bin/activate        # on Windows: venv\Scripts\activate
pip install -r requirements.txt

# Create a .env file with a secret key
echo "SECRET_KEY=change-me" > .env

flask --app run.py db upgrade   # create the database
flask --app run.py run --debug
```

Open http://127.0.0.1:5000, register an account, then make it an admin:

```bash
flask --app run.py make-admin <your-username>
```

Other admin commands:

```bash
flask --app run.py backup-db
flask --app run.py restore-db backups/<file>.db
```

## Possible next steps

- Let all family members submit recipes, with admin approval
- Recipe categories and tags, and search by ingredient
- Deployment with a production database (e.g. PostgreSQL)
