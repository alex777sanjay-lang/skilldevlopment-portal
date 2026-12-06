# SkillConnect — Local Skill Development & Employment Information Portal

SkillConnect is a full-stack **Python + Flask** web application connecting local job seekers, students, skilled individuals, training centres, and employers on one cohesive portal.

> **Transparency Note:** Demonstration records seeded by `init_db.py` are clearly marked with a **Sample Demo** badge (`is_sample=True`), distinguishing them from verified public learning portals and partner postings (`is_sample=False`).

---

## 1. Key Features Implemented

- **Home Page (`/`)**: Hero search bar across jobs/courses/centres, featured jobs, popular skill categories, in-demand skills, featured training programmes, "How SkillConnect Works", live platform statistics, and clearly labelled sample testimonials.
- **Authentication & Security (`/register`, `/login`, `/admin/login`)**: Werkzeug password hashing, CSRF protection (`Flask-WTF`), server-side validation, secure session cookies, and separate Candidate vs. Administrator authentication.
- **User Dashboard (`/dashboard`) & Profile (`/profile`)**: Profile completion meter, quick skill tag picker, recently viewed jobs, search history, saved jobs, and unread notifications.
- **Job Opportunities (`/jobs`, `/jobs/<id>`)**: Search & filter by keyword, location, qualification, job type, and skill; duplicate-application prevention (database unique constraint + server check); job bookmarking.
- **Skill Development Courses (`/courses`) & Training Centres (`/centres`)**: Search and filter courses by category, skill level, and learning mode; search training centres by location and skill.
- **Skill-Based Recommendations (`/recommendations`)**: Transparent, deterministic skill-matching engine (`round(matching_skills / required_skills * 100)`) showing matched skills, missing skills, and recommended courses/centres to close skill gaps.
- **My Applications (`/applications`)**: Status tracker displaying `Pending`, `Shortlisted`, `Selected`, and `Rejected` statuses.
- **Protected Admin Console (`/admin`)**: Platform metrics, full Add/Edit/Delete for Jobs, Courses, and Training Centres, Registered Users table, and Application Status updates (which automatically notify the candidate).

---

## 2. Folder Structure

```text
skillweb/
├── app.py                     # Flask application factory & entry point
├── config.py                  # SQLite (dev) & PostgreSQL (prod) configuration
├── extensions.py              # SQLAlchemy & CSRFProtect instances
├── models.py                  # Relational SQLAlchemy models & constraints
├── init_db.py                 # Database initialization & seed script
├── requirements.txt           # Python package dependencies
├── Procfile                   # Gunicorn command for Render deployment
├── render.yaml                # Render Blueprint deployment spec
├── .env.example               # Environment variables template
├── routes/
│   ├── main.py                # Home page & global search
│   ├── auth.py                # User & Admin auth + route guards
│   ├── user.py                # Dashboard, profile, bookmarks, notifications
│   ├── jobs.py                # Jobs directory, detail, apply, applications
│   ├── learning.py            # Courses, training centres, recommendations
│   └── admin.py               # Admin console & CRUD management
├── services/
│   ├── recommendations.py     # Transparent skill match & course gap engine
│   └── helpers.py             # Notifications, history, popular skills
├── static/
│   ├── css/style.css          # Natural Green responsive theme
│   ├── js/main.js             # Skill tag picker, loading states, confirmations
│   └── img/logo.svg           # SkillConnect SVG brand mark
├── templates/                 # Jinja2 HTML templates (public, user, admin, errors)
└── tests/
    └── test_app.py            # Automated end-to-end Flask test suite
```

---

## 3. Demo Login Credentials

Use these seeded accounts to test both portals immediately:

| Role | Login URL | Username / Email | Password |
| :--- | :--- | :--- | :--- |
| **Candidate (Demo User)** | `/login` | `demo.user@skillconnect.local` | `Demo@123` |
| **Second Candidate** | `/login` | `meera.rao@skillconnect.local` | `Meera@123` |
| **Administrator** | `/admin/login` | `admin` | `Admin@123` |

---

## 4. Step-by-Step Installation & Running in VS Code

### Prerequisites
- **Python 3.11, 3.12, or 3.13** installed from [python.org](https://www.python.org/downloads/) (during Windows installation, check **"Add python.exe to PATH"**).
- **Visual Studio Code** with the official **Python** extension.

### Steps in VS Code Terminal
1. Open the `skillweb` folder in VS Code (`File -> Open Folder...`).
2. Open the integrated terminal (`Ctrl + \``).
3. Create a virtual environment:
   ```powershell
   python -m venv .venv
   ```
4. Activate the virtual environment:
   - **Windows PowerShell:**
     ```powershell
     .\.venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     source .venv/bin/activate
     ```
5. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
6. *(Optional)* Copy `.env.example` to `.env` and customize `SECRET_KEY`. (If skipped, local SQLite at `instance/skillconnect.db` works automatically.)
7. Initialize the database and sample data:
   ```powershell
   python init_db.py
   ```
8. Start the Flask development server:
   ```powershell
   python app.py
   ```
9. Open your browser to **http://127.0.0.1:5000**.

### Running Automated Tests
```powershell
python -m unittest discover -s tests -v
```

---

## 5. Testing Every Major Feature (Demo Walkthrough)

1. **Home Page & Search**: Visit `/`, enter `Python` in the hero search bar, and verify matching jobs appear.
2. **Registration & Login**: Go to `/register`, create a new candidate account, verify password mismatch validation and duplicate email prevention.
3. **Profile & Skills**: Log in as `demo.user@skillconnect.local`, go to `/profile`, click skill tags (e.g., add `Flask` and `Git`), save, and check that the profile completion percentage increases.
4. **Skill-Based Recommendations**: Visit `/recommendations`, verify exact match percentages, matched vs. missing skills, the transparent formula card, and suggested courses/centres for missing skills.
5. **Job Search, Bookmark & Duplicate-Safe Apply**: Go to `/jobs`, filter by location or job type, bookmark a job, open its details page, and apply. Try applying again and confirm duplicate application is blocked.
6. **My Applications**: Visit `/applications` and verify application dates and status badges (`Pending`, `Shortlisted`, etc.).
7. **Courses & Training Centres**: Filter `/courses` by category/mode and search `/centres` by city (`Bengaluru`, `Mysuru`) or skill.
8. **Admin Console**: Log in at `/admin/login` (`admin` / `Admin@123`). Add a new job, edit it, and change an applicant's status in `/admin/applications`. Log back in as the candidate and verify the new notification appears in `/dashboard` and `/applications`.

---

## 6. Troubleshooting Common Errors

- **Error: `python` opens Microsoft Store or fails with "cannot be accessed by the system"**
  - Uninstall the Windows Store alias or disable **App execution aliases** (`Settings -> Apps -> Advanced app settings -> App execution aliases` -> turn off `python.exe` / `python3.exe`) and install official Python 3.12 from python.org.
- **Error: `Activate.ps1 cannot be loaded because running scripts is disabled`**
  - Run once in PowerShell: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`
- **Error: `Port 5000 is already in use`**
  - Run with a different port: `$env:PORT=5050; python app.py`
- **Resetting Sample Data**:
  - Stop the server, delete `instance/skillconnect.db`, and run `python init_db.py` again.

---

## 7. Public Deployment Guide (GitHub + Render + PostgreSQL)

Follow these steps to publish SkillConnect online with a shareable HTTPS URL:

1. **Push Code to GitHub**:
   - Create a new repository on GitHub (e.g., `skillconnect-portal`).
   - Run in your project folder:
     ```bash
     git init
     git add .
     git commit -m "Initial SkillConnect full-stack application"
     git branch -M main
     git remote add origin https://github.com/<your-username>/skillconnect-portal.git
     git push -u origin main
     ```
2. **Create PostgreSQL Database on Render**:
   - Sign in at [render.com](https://render.com) with GitHub.
   - Click **New + -> PostgreSQL**, select the **Free** plan, and create the database.
   - Copy the **Internal Database URL** (or use `render.yaml` Blueprint deployment which wires it automatically).
3. **Create Web Service on Render**:
   - Click **New + -> Web Service** and connect your GitHub repository.
   - **Runtime**: `Python 3`
   - **Build Command**: `pip install -r requirements.txt && python init_db.py`
   - **Start Command**: `gunicorn app:app`
   - Add **Environment Variables**:
     - `FLASK_ENV` = `production`
     - `SECRET_KEY` = *(any long random string)*
     - `DATABASE_URL` = *(paste your Render PostgreSQL URL)*
     - `AUTO_SEED_DB` = `true`
4. **Deploy & Verify**:
   - Click **Create Web Service**. Once the build finishes, Render gives you a public URL (e.g., `https://skillconnect-portal.onrender.com`).
   - Immediately log in as `admin` (`Admin@123`) and change/secure credentials if publishing long-term.
