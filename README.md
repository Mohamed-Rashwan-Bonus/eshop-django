# E-Shop — Django E-Commerce Store

A simple online store built with Django. Customers can browse products, search and filter, add items to a cart, check out, and review their orders. Admins manage products, categories, and orders from the Django admin panel.

Built as the ITI final project (team of 8).

![E-Shop home page](docs/screenshots/home.png)

![Product listing page](docs/screenshots/shop.png)

## Features

- Product catalogue with categories, search, filters, and sorting
- Product cards with **New**, **Low stock**, and **Out of stock** badges
- Session-based shopping cart with quick add
- Single-page checkout with shipping details and a live order review
- Customer accounts: register, login, profile, and order history
- Egyptian phone number validation on sign-up
- White Friday discounts and deals
- Admin panel for products, categories, and orders
- Demo data: 10 sample products (`seed`) or 150 real products with photos (`seed_real`)

## Tech Stack

| Part | Tools |
| --- | --- |
| Backend | Python, Django (MVT) |
| Database | PostgreSQL (SQLite is supported as a fallback) |
| Frontend | HTML, CSS, Bootstrap 5, JavaScript |
| Deploy | Gunicorn, WhiteNoise, Render ready |

## Quick Start (Windows)

The easiest way is to double-click **`setup.bat`**. It creates a virtual environment, installs the requirements, sets up the database, and starts the server. (The Arabic setup guide is in `SETUP.md`.)

Manual setup:

```powershell
py -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python manage.py migrate
python manage.py createsuperuser
python manage.py seed          # 10 demo products
# or: python manage.py seed_real   # 150 real products with photos
python manage.py runserver
```

Or just double-click **`run.bat`**.

- Store: <http://127.0.0.1:8000/>
- Admin: <http://127.0.0.1:8000/admin/>

## Database

PostgreSQL is the default: `localhost:5432`, database `ecommerce_db`, user/password `postgres`/`postgres` (see `.env.example`). To use SQLite instead, set `DB_ENGINE=sqlite` in `.env`. `setup.bat` switches to SQLite automatically if PostgreSQL is not reachable.

## Project Structure

```text
accounts/     users, profile, login, registration
catalog/      categories, products, search, seed commands
cart/         session cart
orders/       checkout and order history
config/       Django settings and URLs
templates/    HTML pages
static/       CSS, JavaScript
```

## Notes

- `.env`, `venv/`, and `media/` are never committed (see `.gitignore`).
- The interface follows simple 2026 UX habits: sticky navbar, live search (`/` focuses it), clear filters, toasts instead of page reloads, and a guided Cart → Checkout → Done flow.

## License

MIT — see [LICENSE](LICENSE).
