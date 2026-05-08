# Craigslist++

Craigslist++ is a small Django app that searches Craigslist for sale listings in the Los Angeles area and displays the scraped results in a Materialize-styled interface.

## Features

- Search Craigslist listings from a web form
- Store submitted searches in the database
- Scrape listing title, price, URL, and image data with `requests` and Beautiful Soup
- Render results as responsive cards
- Heroku-compatible process definition with Gunicorn

## Tech Stack

- Python 3
- Django 3.2
- SQLite for local development
- Beautiful Soup and Requests for scraping
- Materialize CSS for UI styling
- Gunicorn, WhiteNoise, and `django-heroku` for deployment support

## Getting Started

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Apply database migrations:

```bash
python manage.py migrate
```

Run the development server:

```bash
python manage.py runserver
```

Open the app at `http://127.0.0.1:8000/`.

## Project Structure

```text
craigslist_clone/   Django project settings and root URLs
my_app/             Search model, views, app URLs, and migrations
templates/          Base layout and search results template
static/             CSS and static assets
Procfile            Gunicorn process for Heroku-style deployment
requirements.txt    Python dependencies
```

## Running Tests

```bash
python manage.py test
```

## Notes

This app scrapes Craigslist HTML, so changes to Craigslist markup can affect search results. The current search URL is scoped to Los Angeles for-sale listings in `my_app/views.py`.
