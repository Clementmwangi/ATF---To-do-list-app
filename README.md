# Todo-List — Full-Stack Task Management Web App

A responsive, multi-user To-Do List web application built with **Django**, **TypeScript**, and **PostgreSQL**. Users can create accounts, organize tasks across multiple lists, set due dates, reorder tasks via drag-and-drop, share lists with collaborators, and switch seamlessly between dark and light themes.

- **Live URL:** `https://atf-to-do-list-app.onrender.com/`
- **Repository:** `https://github.com/Clementmwangi/ATF---To-do-list-app`

---

## Judge Test Account

Use the pre-seeded account below to inspect the app immediately (includes sample lists with open, completed, and overdue items):

- **Email:** `judge@todoapp.demo`
- **Password:** `JudgeDemoPassword2026!`

*(You may also register a brand-new account directly via the Sign Up page.)*

---

## Features Implemented

### Core Requirements
- **Authentication & Session Persistence:** Email/password registration, login, and CSRF-protected logout powered by `django-allauth`, with 14-day persistent sessions and route protection redirecting anonymous visitors to `/accounts/login/`.
- **Validation & Error Feedback:** Clear inline and alert messages for invalid credentials, duplicate email addresses, mismatched passwords, and empty inputs.
- **List Management:** Create lists, inline-rename lists, delete lists with an accessible confirmation dialog, and view live open-task counters per list.
- **Item Management:** Add tasks, inline-edit task text (via button or double-click), toggle completion state (completed items are struck through and sorted to the bottom), and delete items.
- **Server-Side Persistence & Data Isolation:** All lists and items are persisted in PostgreSQL with UUID primary keys and strict query-level ownership/collaborator filtering so users can never read or mutate another user's private data via URL or API tampering.

### Stretch Goals Completed
- **Due Dates & Overdue Highlighting:** Optional due dates on tasks with automatic overdue highlighting for uncompleted past-due items.
- **Drag-and-Drop Reordering:** Reorder tasks smoothly using `SortableJS`, persisting custom positions to PostgreSQL.
- **Filtering & Bulk Cleanup:** Filter any list by **All**, **Open**, or **Done**, plus a one-click **Clear completed** action.
- **List Sharing:** Owners can share lists with other registered users by email for real-time collaboration.
- **Password Reset & OAuth Support:** Built-in password reset flow and optional Google/GitHub sign-in via `django-allauth`.
- **Accessibility & Responsive Design:** Mobile slide-over drawer, desktop split layout, keyboard navigation (`Enter` to save, `Escape` to cancel/close modals), ARIA labels, and `prefers-reduced-motion` support.
- **Dark & Light Mode:** Persistent theme switcher (`localStorage`) with zero-flash initial paint.
- **Automated CI Pipeline:** GitHub Actions workflow running TypeScript type-checking (`tsc --noEmit`), bundle compilation, and Django integration tests against PostgreSQL on every push.

---

## Tech Stack & Hosting

- **Backend:** Python 3.12, Django 5, `django-allauth`, Gunicorn, WhiteNoise
- **Frontend:** TypeScript (`esbuild` bundler), `SortableJS`, semantic CSS custom properties (`theme.css`)
- **Database:** PostgreSQL (hosted on [Neon](https://neon.tech))
- **Hosting & CI:** [Render](https://render.com) (HTTPS web service) & GitHub Actions

---

## Running Locally

### Prerequisites
- Python 3.11+
- Node.js 18+
- A PostgreSQL database URL (local PostgreSQL or a free [Neon](https://neon.tech) database)

### Setup Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Clementmwangi/ATF---To-do-list-app.git
   cd ATF---To-do-list-app
   ```

   2. **Create and activate a Python virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install Python and Node dependencies:**
   ```bash
   pip install -r requirements.txt
   npm install
   ```

4. **Configure environment variables:**
   Copy `.env.example` to `.env` and fill in your values:
   ```bash
   cp .env.example .env
   ```
   ```env
   DEBUG=True
   SECRET_KEY=replace-with-a-random-secret-key
   DATABASE_URL=postgresql://user:password@host:5432/dbname?sslmode=require
   ALLOWED_HOSTS=localhost,127.0.0.1
   ```
   Get DATABASE_URL from neon by creating a new project and toggling pooled connection on
   Get the secret key by running:
   ```bash
   python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
   ```

5. **Build the TypeScript bundle & apply database migrations:**
   ```bash
   npm run build
   python manage.py migrate
   ```

6. **(Optional) Seed the demo account & run tests:**
   ```bash
   python manage.py seed_judge
   python manage.py test
   ```

7. **Start the development server:**
   ```bash
   python manage.py runserver
   ```
   Visit `http://127.0.0.1:8000/` in your browser.


---

