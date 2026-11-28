# SCMS-AI — Smart College Management System

<p align="center">
  <strong>An AI-powered college management platform built with Flask, FastAPI, SQLite, and optional Ollama/Gemini integration.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/Flask-Web%20UI-000000?logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/FastAPI-REST%20API-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/AI-Ollama%20%7C%20Gemini-8E75B2" alt="AI">
</p>

---

## 📌 Project Overview

**SCMS-AI (Smart College Management System)** is a local-development college management application designed to bring important academic and administrative activities into one platform.

It combines a **Flask-based web interface**, a **FastAPI REST API**, and an **SQLite database**. The system supports role-based access for students, faculty members, and administrators. It also includes an AI chat assistant that can connect to a local Ollama model or the optional Google Gemini API.

The project is built as an extensible academic software project and can be run locally on Windows with Python.

## ✨ Key Features

### 🔐 Authentication and User Management
- Sign in and account creation for students and faculty.
- OTP-based account verification.
- Role-based access for Student, Faculty, and Main Admin.
- Admin tools to create users, update roles, and activate or deactivate accounts.
- Optional email OTP and SMS notifications.

### 🎓 Academic Management
- Manage courses, semesters, and subjects.
- Student enrollment workflows.
- Attendance and marks management.
- Assignments and student submissions.
- Timetable and academic notices.
- Role-targeted notifications.

### 🤖 AI Assistant
- AI chat interface with conversation history stored per user.
- Connect to a local model through Ollama.
- Optional integration with the Google Gemini API.
- Quick prompts and optional voice input/output.
- Upload support for PDF, DOCX, and TXT documents.
- Image preview and optional Tesseract OCR support.

### 📊 Dashboard and Interface
- Role-based dashboards and dashboard counters.
- Responsive interface with sidebar navigation.
- Separate experiences for students, faculty, and administrators.

## 🧱 Architecture

The project separates the web interface, API routes, database layer, and AI providers.

```mermaid
flowchart TD
    U[Student / Faculty / Admin] --> UI[Flask Web Interface]
    UI --> API[FastAPI REST API]
    API --> DB[(SQLite Database)]
    API --> AUTH[Authentication and Role Checks]
    API --> AIAI[AI Assistant Route]
    AIAI --> O[Ollama Local Model]
    AIAI --> G[Optional Gemini API]
    API --> N[Notifications]
    N --> SMTP[Optional SMTP Email]
    N --> SMS[Optional Twilio SMS]
```

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| Programming Language | Python 3.11+ |
| Web Interface | Flask, HTML, CSS, JavaScript |
| REST API | FastAPI |
| Database | SQLite |
| AI Integration | Ollama, Google Gemini API |
| Authentication | OTP verification, role-based access, JWT-related backend configuration |
| Document Processing | PDF, DOCX, TXT; optional Tesseract OCR |
| Notifications | SMTP email, optional Twilio SMS |
| API Documentation | Swagger UI, ReDoc |

## 📂 Project Structure

```text
SCMS-AI/
│
├── app.py
├── README.md
├── scms_ai.db
│
├── backend/
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── security.py
│   ├── services.py
│   ├── requirements.txt
│   ├── .env.example
│   ├── .gitignore
│   ├── README.md
│   │
│   └── routes/
│       ├── academic.py
│       ├── admin.py
│       ├── ai.py
│       ├── auth.py
│       ├── notifications.py
│       └── student.py
│
└── frontend/
    ├── static/
    │   ├── app.js
    │   ├── style.css
    │   └── campus-hero.png
    │
    └── templates/
        ├── index.html
        ├── dashboard.html
        ├── signup.html
        └── verify.html
```

> **Note:** `scms_ai.db` is the SQLite database file used by the application. It may be created locally when the project runs.

## 🖼️ Screenshots

Add your actual project screenshots in this section when they are ready.

<!-- Replace the placeholders below with screenshots committed to your repository. -->
<!--
<p align="center">
  <img src="docs/screenshots/login.png" width="80%" alt="SCMS-AI Login Page">
  <br><em>Login Page</em>
</p>

<p align="center">
  <img src="docs/screenshots/dashboard.png" width="80%" alt="SCMS-AI Dashboard">
  <br><em>Dashboard</em>
</p>
-->

## ⚙️ Requirements

- Python **3.11 or newer**
- Git
- Windows and VS Code recommended
- Ollama (optional, for local AI)
- SMTP credentials (optional, for email OTP)
- Twilio credentials (optional, for SMS notifications)
- Google Gemini API key (optional, for Gemini-based AI)

## 🚀 Installation and Setup

### 1. Clone the repository

```powershell
git clone https://github.com/adityaraj150107-star/SCMS-AI.git
cd SCMS-AI
```

### 2. Create and activate a virtual environment

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks script activation, run the following command in the current terminal and activate again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 3. Install backend dependencies

```powershell
pip install -r backend\requirements.txt
```

### 4. Configure environment variables

Create a local environment file from the provided example:

```powershell
Copy-Item backend\.env.example backend\.env
```

Open `backend/.env` and add the values you need. Keep API keys, passwords, and secret values private. Do not commit your real `.env` file.

## 🔑 Environment Configuration

The backend supports the following configuration groups. Set only the integrations you intend to use; optional services can remain unconfigured.

| Variable | Purpose |
|---|---|
| `FLASK_SECRET_KEY` | Flask session secret |
| `JWT_SECRET` | Secret used for JWT-related backend security |
| `BOOTSTRAP_ADMIN_EMAIL` | Email for the initial admin account |
| `BOOTSTRAP_ADMIN_PASSWORD` | Password for the initial admin account |
| `DEV_SHOW_OTP` | Local-development OTP display fallback |
| `SMTP_HOST` | SMTP server host |
| `SMTP_PORT` | SMTP server port |
| `SMTP_USER` | SMTP account username |
| `SMTP_PASSWORD` | SMTP account password or app password |
| `SMTP_FROM` | Sender email address |
| `TWILIO_ACCOUNT_SID` | Twilio account SID |
| `TWILIO_AUTH_TOKEN` | Twilio authentication token |
| `TWILIO_FROM_NUMBER` | Twilio sender phone number |
| `GEMINI_API_KEY` | Optional Google Gemini API key |

Use the exact variable names and defaults documented in `backend/.env.example` and the backend configuration.

> **Security:** `DEV_SHOW_OTP=true` is intended only as a local development fallback. Disable it before sharing or deploying the application. Never publish credentials or secret keys.

## ▶️ Run the Project

Run the commands from the **project root directory**.

### Start the FastAPI backend

Open a terminal in the project root:

```powershell
python -m uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

FastAPI documentation:

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

### Start the Flask web interface

Open a second terminal in the project root, activate the virtual environment, and run:

```powershell
py app.py
```

Open the web application:

- Flask UI: http://127.0.0.1:5000

### Start Ollama (optional)

If you want to use a local AI model, install Ollama and run:

```powershell
ollama serve
```

In another terminal, download the example model:

```powershell
ollama pull llama3.2
```

Keep the Ollama service running while using the local AI option.

## 🧠 AI Assistant Configuration

SCMS-AI supports two AI provider options:

| Provider | Description |
|---|---|
| Ollama | Runs a supported language model locally on your computer. |
| Google Gemini | Optional cloud AI integration configured with your Gemini API key. |

Choose and configure the provider using the settings supported by the backend. AI availability depends on the selected provider being installed, running, and correctly configured.

The assistant is designed to support user queries and document-related workflows. It should not be treated as an authority for official academic decisions or as a replacement for verified college records.

## 📬 Email and SMS Notifications

- Configure the SMTP variables to enable email-based OTP and email notifications.
- Configure the Twilio variables to enable SMS features.
- These integrations are optional and depend on valid provider credentials and service availability.

## 🔄 Typical Application Workflow

1. A student or faculty member opens the Flask web interface.
2. The user signs in or creates an account and completes the configured verification process.
3. The application provides features according to the user's assigned role.
4. Academic activities are handled through the backend API and stored in SQLite.
5. Users can access the AI assistant when an AI provider is configured.
6. Administrators manage users and relevant academic workflows through their dashboard.

## 🔒 Security Notes and Limitations

- This project is intended for learning, demonstration, and local development; it is not a certified production ERP.
- Configure strong, unique secret values before sharing or deploying the project.
- Do not commit `.env` files, API keys, passwords, OTPs, or private database content.
- Before production use, review HTTPS, CSRF protection, session and token handling, authorization rules, rate limiting, audit logging, backups, and data-retention policies.
- Email and SMS features require valid third-party provider configuration.
- AI responses may be inaccurate and should be reviewed. The AI assistant does not automatically modify official academic records.
- Full vision-model image reasoning is not included; image preview and optional OCR support are separate capabilities.

## 🛣️ Future Improvements

- Add automated tests for authentication, API endpoints, and academic workflows.
- Improve deployment configuration and production security hardening.
- Expand reporting and analytics for academic activities.
- Add further integrations based on college requirements.

## 👨‍💻 Author

**Aditya Raj**

- GitHub: [adityaraj150107-star](https://github.com/adityaraj150107-star)
- Portfolio: [Aditya Raj Portfolio](https://adityaraj150107-star.github.io/Aditya_Raj_Portfolio/)

---

<p align="center">
  <strong>SCMS-AI — Smart College Management System</strong><br>
  Built to bring college workflows and AI assistance together.
</p>
