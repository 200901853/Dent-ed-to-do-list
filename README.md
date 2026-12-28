# TaskFlow — Multi-User To-Do List Web App

## What Was Built
TaskFlow is a responsive, multi-user to-do list web application built for the ATF Warm Up Exercise.

### Core Features
- **Authentication:** Email/password sign-up, login, logout, persistent sessions across page refreshes, route protection for signed-out visitors, and clear validation errors for empty fields, wrong credentials, and duplicate accounts.
- **Lists:** Create, rename, and delete lists (with a confirmation modal), showing open item counts per list.
- **Items:** Add, inline-edit, toggle done/open (completed items are struck through and moved to the bottom), and delete items.
- **Stretch Features:** Filter items by All / Open / Done and one-click "Clear completed".
- **Security & Data Isolation:** Hashed passwords (`werkzeug.security`), CSRF protection (`Flask-WTF`), `HttpOnly`/`SameSite`/`Secure` cookies, environment-based secrets, and server-side ownership checks on every list and item query so users can never view or modify another user's data.

## Live Demo & Test Account
- **Live URL:** `https://<your-app-name>.onrender.com`
- **Test Account Email:** `judge@example.com`
- **Test Account Password:** `JudgePass123!`

## Tech Stack & Hosting
- **Backend:** Python 3, Flask, Flask-SQLAlchemy, Flask-Login, Flask-WTF, Gunicorn
- **Frontend:** Server-rendered Jinja2 templates, semantic HTML5, responsive CSS3, minimal vanilla JS
- **Database:** PostgreSQL (Neon) in production; SQLite for zero-config local development
- **Hosting:** Render Web Service (public HTTPS)

## Local Setup
1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo>.git
   cd <your-repo>