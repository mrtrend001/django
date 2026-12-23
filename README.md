# Django Web Application

A Django project that combines user registration and login, a clothing catalog with create/read/update/delete pages, a book listing, and a web parser that collects film titles from [broadway.kg](https://broadway.kg/) and stores them in SQLite. Pages are server-rendered with Django templates, and catalog records can also be managed through the Django admin.

## Key Features

- **User accounts** — Registration at `/`, login at `/login/`, and a registered-user list at `/users/`, built with Django’s `UserCreationForm`, `AuthenticationForm`, and `LoginView`.
- **Clothing catalog CRUD** — List items at `/cloth`, open a detail page, add a new item (including an image upload), update an item, and delete an item. Each item stores name, image, composition, size, manufacturer, availability, and branch.
- **Item reviews** — A `Reviews` model is linked to catalog items. Existing review text is shown on the item detail page. Reviews and catalog items are registered in the Django admin.
- **Book listing** — `/book` renders books from the database with title, cover image, description, type, genre, and created date.
- **Film parser** — `/start_parsing/` submits a form that fetches broadway.kg with `requests`, extracts release titles, URLs, and poster images with BeautifulSoup, and saves them as `TvParser` records. `/film_parser/` lists the saved films.
- **Django admin** — Staff can manage site data at `/admin/`. `Book`, `Surv`, and `Reviews` are registered in admin.
- **Media uploads** — Uploaded images are stored under `media/` and served through Django’s media URL settings.

## Tech Stack

| Area | Technology |
| --- | --- |
| Language | Python |
| Web framework | Django 4.2.1 |
| Database | SQLite (`db.sqlite3`) |
| HTML parsing | BeautifulSoup 4 (`beautifulsoup4`) |
| HTTP requests | `requests` |
| Image handling | Pillow |
| Frontend | Django templates, HTML, CSS |

Pinned package versions are listed in `requirements.txt`.

## Project Structure

```text
.
├── manage.py
├── requirements.txt
├── db.sqlite3
├── main/                 # Project settings, root URLs, WSGI/ASGI
├── user/                 # Registration, login, and user list
├── man_shop/             # Clothing catalog models, forms, and CRUD views
├── book/                 # Book model and listing views
├── parser_app/           # Parser form, scraper, and film list
├── cloth/                # Additional product/order models and views (not wired into INSTALLED_APPS or root URLs)
├── templates/            # Shared HTML templates
│   ├── user/
│   ├── man/
│   └── crud/
├── static/css/           # Stylesheet
└── media/                # Uploaded images
```

Installed apps in `main/settings.py` are `book`, `man_shop`, `parser_app`, and `user`.

## Main Routes

| Path | Description |
| --- | --- |
| `/` | Registration form |
| `/login/` | Login form |
| `/users/` | List of registered users |
| `/cloth` | Clothing catalog |
| `/cloth_detail/<id>/` | Clothing item detail and reviews |
| `/add-cloth/` | Create a clothing item |
| `/cloth_detail/<id>/update/` | Update a clothing item |
| `/cloth_detail/<id>/delete/` | Delete a clothing item |
| `/book` | Book listing |
| `/start_parsing/` | Start the film parser |
| `/film_parser/` | Parsed film list |
| `/admin/` | Django admin |

## Local Setup

### Prerequisites

- Python 3.11 (the version configured for this project; required by the pinned Pillow 9.5.0 package)
- `pip` and `venv`

### Install and run

```bash
git clone https://github.com/mrtrend001/django.git
cd django

python -m venv .venv
source .venv/bin/activate
# On Windows: .venv\Scripts\activate

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in a browser.

### Optional: Django admin

```bash
python manage.py createsuperuser
```

Then sign in at [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/).

The parser at `/start_parsing/` needs outbound network access to `https://broadway.kg/`.
