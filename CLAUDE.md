# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"Cad Web" — a Django (6.x) server-rendered CRUD/admin-dashboard app (Portuguese UI: code comments, labels and identifiers are in pt-BR). Currently an early skeleton: the `home` app has only an `index` view; `models.py`, `forms.py`, `admin.py` and `tests.py` are empty. The sidebar menu (`templates/menu.html`) already lists the planned cadastros: Categorias, Produtos, Clientes, Pedidos (links are `#` placeholders).

## Commands

Run from the repo root on Windows with the local `venv`:

```
venv\Scripts\activate
pip install -r requirements.txt
python manage.py runserver
python manage.py makemigrations home
python manage.py migrate
python manage.py test                       # all tests
python manage.py test home.tests.SomeTest.test_x   # single test
python manage.py collectstatic --noinput    # needed for whitenoise manifest storage when DEBUG=False
```

There is no linter or formatter configured.

## Architecture

- `pweb/` is the Django project package (settings, root URLconf, WSGI). `pweb/urls.py` includes `home.urls` at `/` plus `admin/`.
- `home/` is the single app; new views/routes go in `home/views.py` and `home/urls.py` (URL names are used in templates via `{% url %}`).
- Templates live in the project-level `templates/` dir (not inside the app). Every page extends `templates/base.html`, which renders the sidebar (`{% include 'menu.html' %}`), Django `messages` as Bootstrap alerts, and a card whose title/body come from the blocks `titulo_conteudo` and `conteudo`. Page-specific JS goes in `{% block javascript %}`.
- Frontend libraries are loaded from CDNs in `base.html`: Bootstrap 5.3, Font Awesome, jQuery 3.6 + jQuery UI, jQuery Mask, Vue 3. No JS build step.
- `base.html` wires up CSS-class conventions globally on page load — use these classes on form inputs instead of writing per-page JS:
  - Masks: `.money`, `.data` (dd/mm/yyyy), `.telefone`, `.cep`, `.cartao`, `.cpf`, `.inteiro`.
  - `.errorlist` (Django form errors) is restyled as a dismissible Bootstrap alert.
  - `.autocomplete` inputs call `autoComplete()` from `static/js/funcoes.js`: the input needs `data-url` (an endpoint taking `?q=` and returning a JSON list of `{id, nome}`) and `data-hidden` (selector of the hidden input that receives the selected `id`).
  - `funcoes.js` also has `loadImage(base64, canvasId)` for drawing a base64 image scaled into a canvas.
- `utils/context_processors.py` injects `data_atual` (current datetime) into every template context.
- Locale settings: `pt-br`, `America/Fortaleza`, `USE_TZ = False`, decimal separator `,` and thousand separator `.` — keep this in mind when parsing/formatting numbers and dates in forms.
- Static files: sources in `static/`, collected to `staticfiles/`, served by WhiteNoise with `CompressedManifestStaticFilesStorage`.

## Deployment

Deployed to Vercel via `vercel.json` (`@vercel/python` building `pweb/wsgi.py`, all routes → WSGI). `ALLOWED_HOSTS` includes `.vercel.app`. The database is SQLite (`db.sqlite3`, git-ignored); `dj-database-url` and `psycopg2-binary` are installed and imported in settings but not yet used to configure `DATABASES`.
