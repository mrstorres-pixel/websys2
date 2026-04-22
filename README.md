# InsightEdge

InsightEdge is an academic early-risk detection and reporting system built with Django, PostgreSQL, Bootstrap 5, and Chart.js. It supports role-based access (Admin / Professor / Counselor) and a rule-based risk scoring logic.

## Prerequisites

- Python 3.11+
- PostgreSQL Server running on `localhost:5432`
- A PostgreSQL database named `insightedge_db`

## Setup (Windows / PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Create a `.env` file in the project root based on `.env.example`.

## Database

Create the database in PostgreSQL:

```sql
CREATE DATABASE insightedge_db;
```

Then run:

```powershell
python manage.py migrate
python manage.py seed_users
python manage.py runserver
```

Open `http://127.0.0.1:8000/`.

## Default Accounts

admin@tip.edu.ph / adminpassword123
professor@tip.edu.ph / professorpassword123
counselor@tip.edu.ph / counselorpassword123
Email: mrstorres@tip.edu.ph
Password: TempPass123!

## Notes

- AI report generation requires `google-generativeai` and a valid `GEMINI_API_KEY`.
- New accounts created from the signup page require admin approval before they can log in.

## Render Deployment

This repository now includes a [`render.yaml`](render.yaml) Blueprint for a fully free Render setup:

- 1 free Python web service
- 1 free Render Postgres database

Free-tier notes:

- Render free web services spin down after 15 minutes of inactivity.
- Render free Postgres expires 30 days after creation unless upgraded.
- Render free web services cannot send SMTP on ports `25`, `465`, or `587`.

Because of that last restriction, the Blueprint sets `DJANGO_MFA_REQUIRE_EMAIL_OTP=0` on Render so login still works on the free tier without email delivery.

### Deploy Steps

1. Push this repo to GitHub.
2. In Render, choose **New > Blueprint**.
3. Select the repo and apply the Blueprint.
4. After the first deploy, open the generated `.onrender.com` URL.

The start command automatically runs:

- `python manage.py migrate`
- `python manage.py seed_users`
- `gunicorn insightedge.wsgi:application --bind 0.0.0.0:$PORT`

If you later move to a paid Render plan and want email MFA again, set `DJANGO_MFA_REQUIRE_EMAIL_OTP=1` and configure an email provider that Render can reach from your chosen plan.
