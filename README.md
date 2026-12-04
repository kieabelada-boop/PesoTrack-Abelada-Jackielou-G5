# CSIT327-G5-Abelada-Jackielou-FirstDjango

Jackielou C. Abelada  
G5

# PesoTrack

**PesoTrack** is a full-stack Django web application designed for small resellers and sari-sari store owners to monitor wholesale purchasing costs, compare store/supplier prices, track weighted average unit costs, and protect retail profit margins.

## Live Deployment

- **Deployment Link:** `https://<your-render-app-name>.onrender.com` *(Replace with your live Render URL after deploying `main`)*
- **Hosting Platform:** Render (Web Service with Gunicorn + WhiteNoise)
- **Hosted Database:** Supabase (PostgreSQL)

## Test Accounts

Use the following test accounts to explore each role on the deployed application:

| Role | Username | Email | Password |
| :--- | :--- | :--- | :--- |
| Administrator (`ADMIN`) | `admin` | `superadmin@cit.edu` | `Jack123@4` |
| Small Reseller (`RESELLER`) | `jackie` | `jackie@gmail.com` | `Jack123@4` |

## Core Features

1. **Product & Purchase-Price Tracking:**
   - Full Create, Read, Update, and Delete (CRUD) workflows for retail products (`Product`) and supplier purchase records (`PriceRecord`) with strict user-level data isolation.
   - Server-side validation enforcing positive prices, valid margin thresholds (`0%–100%`), non-future purchase dates, positive batch quantities, and unique product names per store owner.
   - Automatic calculation of unit profit, profit margin %, markup %, price shifts, automated low-margin/loss dashboard alert banners, and one-click suggested selling price recovery.

2. **Supplier & Store Price Comparison:**
   - Batch quantity tracking (`quantity` per purchase record) to compute total units purchased, total purchase spend, and weighted average purchasing cost.
   - Product overview (`product_detail.html`) with **Compare stores** and **Purchase history** tabs highlighting the `LOWEST` supplier price, price difference vs. lowest cost, and unit savings potential across stores.
   - Interactive modals in the product overview for logging new purchase batches and adjusting retail selling prices with live margin recalculation.

3. **Authentication, Roles & Hardening:**
   - User registration, login, logout, and profile management with `@login_required` protection and view-level role enforcement (`Small Reseller` and `Administrator`).
   - Single-admin registration enforcement and automatic Django Admin (`/admin/`) connection for the Administrator account.
   - Dedicated Administrator Dashboard focused strictly on monitoring registered small resellers and store owners.
   - Atomic multi-step database transactions (`transaction.atomic()`), CSRF protection, POST-only mutations/deletions with confirmation pages, and custom `404` / `500` error pages.

## Tech Stack

- **Backend:** Python 3.12+, Django 6.1.2, Gunicorn
- **Static Files:** WhiteNoise (`CompressedStaticFilesStorage`)
- **Database:** PostgreSQL (Supabase)
- **Frontend:** Django Templates, HTML5, CSS3, Bootstrap 5

## Local Setup & Run Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/kieabelada-boop/PesoTrack-Abelada-Jackielou-G5.git
   cd PesoTrack-Abelada-Jackielou-G5
   ```

2. **Create and activate a virtual environment:**
   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Copy `.env.example` to `.env` and fill in your credentials (`.env` is ignored by git and never committed):
   ```bash
   cp .env.example .env
   ```
   Required variables:
   - `SECRET_KEY` — Django secret key
   - `DEBUG` — `True` for local development, `False` for production
   - `ALLOWED_HOSTS` — Comma-separated allowed hosts (e.g., `localhost,127.0.0.1`)
   - `CSRF_TRUSTED_ORIGINS` — Comma-separated HTTPS origins for production (e.g., `https://your-app.onrender.com`)
   - `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_SSLMODE` — Hosted PostgreSQL / Supabase credentials (or `DATABASE_URL`)

5. **Apply database migrations:**
   ```bash
   python manage.py migrate
   ```

6. **Run the development server:**
   ```bash
   python manage.py runserver
   ```
   Open `http://127.0.0.1:8000/` in your browser.

## Running Automated Tests

PesoTrack includes **31 automated Django test cases** (`20` in `products` and `11` in `accounts`) covering core CRUD operations, profit-margin and supplier-comparison calculations, valid and invalid form inputs, login requirements, cross-user record isolation (`404` enforcement), role-based access control, single-admin enforcement, and custom `404` error handling.

- **Run the entire test suite:**
  ```bash
  python manage.py test
  ```
- **When running against Supabase / managed PostgreSQL (if test DB teardown is restricted):**
  ```bash
  python manage.py test --keepdb
  ```
- **Run tests for a specific app:**
  ```bash
  python manage.py test products
  python manage.py test accounts
  ```

## Deployment Steps (Render + Supabase)

1. **Prepared production configuration on branch `deploy/production-settings`:**
   - Removed all hardcoded secrets and database credentials from `pesotrack/settings.py` and `.env.example`; all sensitive values are loaded strictly from environment variables.
   - Configured `DEBUG = False` by default, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `SECURE_PROXY_SSL_HEADER`, and HTTPS secure cookie/redirect settings.
   - Installed `gunicorn` and `whitenoise`, added `WhiteNoiseMiddleware` and `STATIC_ROOT` (`staticfiles/`), and updated `requirements.txt`.
   - Added `build.sh` (installs requirements, runs `collectstatic --no-input`, and applies migrations) and `Procfile` (`web: gunicorn pesotrack.wsgi:application`).
2. **Merged changes following the branching workflow:**
   - Opened Pull Request `deploy/production-settings` → `develop`, then merged `develop` → `main`.
3. **Created a Render Web Service from the `main` branch:**
   - Connected the public GitHub repository `PesoTrack-Abelada-Jackielou-G5` (`main` branch).
   - **Build Command:** `./build.sh` (or `pip install -r requirements.txt && python manage.py collectstatic --no-input && python manage.py migrate`)
   - **Start Command:** `gunicorn pesotrack.wsgi:application`
   - Set environment variables in the Render Dashboard: `SECRET_KEY`, `DEBUG=False`, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_SSLMODE=require`, and `PYTHON_VERSION=3.12.8`.
4. **Verified live deployment over HTTPS:**
   - Tested login for both Administrator (`admin`) and Small Reseller (`jackie`) accounts in an incognito window.
   - Verified static assets (Bootstrap & Django Admin CSS/JS), CRUD operations, supplier comparisons, margin alerts, and custom `404` error page on invalid URLs.
