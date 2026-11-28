<div align="center">

# 🎓 SCMS-AI
### Smart College Management System

**A role-based college management platform with a Flask web UI, FastAPI REST API, SQLite database, academic workflows, and an AI chat assistant.**

<p>
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11+" />
  <img src="https://img.shields.io/badge/Flask-Web_UI-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/FastAPI-REST_API-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/AI-Ollama%20%7C%20Gemini-8A2BE2?style=for-the-badge" alt="AI integrations" />
</p>

<p>
  <a href="#-overview">Overview</a> ·
  <a href="#-project-structure">Project Structure</a> ·
  <a href="#-installation--setup">Installation</a> ·
  <a href="#-run-the-project">Run Project</a> ·
  <a href="#-author">Author</a>
</p>

</div>

---

## 📌 Overview

**SCMS-AI (Smart College Management System)** is a local-development college management project that brings academic and administrative workflows into one application. It combines a **Flask web interface**, a **FastAPI REST API**, **SQLite persistence**, role-based access, and an AI chat agent.

The AI assistant can connect to a local **Ollama** model or an optional **Gemini API**. The project is designed for learning, development, and demonstration.

## ✨ Key Features

| Module | Features |
|---|---|
| 🔐 Authentication | Sign in, student/faculty signup, OTP verification, and account switching by signing in to another account |
| 👥 Role-based access | Separate Student, Faculty, and Main Admin experiences |
| 📚 Academic management | Courses, semesters, subjects, enrollment, attendance, marks, assignments, submissions, and timetable |
| 📢 Communication | Notices, role-targeted notifications, email OTP, and optional SMS |
| 🤖 AI assistant | Per-user chat history, quick prompts, optional voice input/output, and Ollama/Gemini integration |
| 📎 File support | PDF, DOCX, and TXT uploads; image preview; optional Tesseract OCR for image text extraction |
| 🛠️ Administration | User creation, role updates, and account activation/deactivation |
| 📱 Responsive UI | Sidebar navigation, animated panels, mobile layouts, and dashboard counters |

## 🧰 Tech Stack

- **Frontend:** Flask, HTML, CSS, JavaScript
- **Backend:** FastAPI, REST API
- **Database:** SQLite
- **AI:** Ollama (local model) or optional Gemini API
- **Email:** SMTP
- **SMS:** Optional Twilio integration
- **Language:** Python 3.11+

## 🗂️ Project Structure

The main source-code layout in this repository is:

```text
SCMS-AI/
│
├── app.py                         # Flask application entry point
├── README.md                      # Main project documentation
├── scms_ai.db                     # SQLite database (created/used by the app)
│
├── backend/
│   ├── __init__.py
│   ├── main.py                    # FastAPI application entry point
│   ├── config.py                  # Application configuration
│   ├── database.py                # SQLite database setup and access
│   ├── security.py                # Authentication/security helpers
│   ├── services.py                # Shared service and integration logic
│   ├── requirements.txt           # Python dependencies
│   ├── .env.example               # Environment-variable template
│   ├── .gitignore
│   ├── README.md                  # Backend notes
│   │
│   └── routes/
│       ├── __init__.py
│       ├── academic.py            # Academic routes
│       ├── admin.py               # Main Admin routes
│       ├── ai.py                  # AI chat routes
│       ├── auth.py                # Authentication and OTP routes
│       ├── notifications.py       # Notification routes
│       └── student.py             # Student routes
│
└── frontend/
    ├── static/
    │   ├── app.js                 # Frontend interactions
    │   ├── style.css              # UI styling and responsive layout
    │   └── campus-hero.png        # Dashboard/landing visual
    │
    └── templates/
        ├── index.html             # Main/login page
        ├── dashboard.html         # Dashboard interface
        ├── signup.html            # Signup page
        └── verify.html            # OTP verification page
```

> **Note:** Local environment folders, Python cache files, and machine-specific files are not part of the source-code structure shown above. Keep your local `.env` file and virtual environment private.

## 🖼️ Project Screenshots

> Screenshots will be added here. The spaces below are reserved for the actual application images. When you share the images, they can be placed in the matching slots without changing the rest of the README.

### 1. Login & Authentication
<!-- Add image here: ![Login and Authentication](docs/screenshots/login-authentication.png) -->
**Screenshot placeholder — Login & Authentication**

### 2. Student Dashboard
<!-- Add image here: ![Student Dashboard](docs/screenshots/student-dashboard.png) -->
**Screenshot placeholder — Student Dashboard**

### 3. Faculty Dashboard
<!-- Add image here: ![Faculty Dashboard](docs/screenshots/faculty-dashboard.png) -->
**Screenshot placeholder — Faculty Dashboard**

### 4. Main Admin Dashboard
<!-- Add image here: ![Main Admin Dashboard](docs/screenshots/admin-dashboard.png) -->
**Screenshot placeholder — Main Admin Dashboard**

### 5. AI Chat Assistant
<!-- Add image here: ![AI Chat Assistant](docs/screenshots/ai-chat-assistant.png) -->
**Screenshot placeholder — AI Chat Assistant**

### 6. API Documentation
<!-- Add image here: ![FastAPI Documentation](docs/screenshots/fastapi-docs.png) -->
**Screenshot placeholder — FastAPI Documentation**

---

## 💻 Requirements

- Python **3.11 or newer**
- Windows and VS Code recommended
- Git (recommended)
- [Ollama](https://ollama.com) installed for local AI (optional when using Gemini)
- SMTP credentials for real email OTP delivery
- Twilio credentials for real SMS delivery (optional)

## 🚀 Installation & Setup

### 1. Download the project

Clone the repository and open the project folder in VS Code:

```powershell
git clone https://github.com/adityaraj150107-star/SCMS-AI.git
cd SCMS-AI
code .
```

Or download the repository ZIP and extract it.

### 2. Create and activate a virtual environment

Open a PowerShell terminal in the project root:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r backend\requirements.txt
```

If PowerShell blocks activation, run this command in the current terminal and try activation again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 3. Configure environment variables

Create your local environment file from the example:

```powershell
Copy-Item backend\.env.example backend\.env
```

Open `backend\.env` and set your own strong values for:

- `FLASK_SECRET_KEY`
- `JWT_SECRET`
- `BOOTSTRAP_ADMIN_EMAIL`
- `BOOTSTRAP_ADMIN_PASSWORD`

Do not publish real passwords, API keys, tokens, SMTP credentials, or populated `.env` files.

### 4. Set up the local AI model (Ollama)

Install Ollama from [ollama.com](https://ollama.com). Download the model used by the project:

```powershell
ollama pull llama3.2
```

The model download is required only when you use local Ollama AI. If you choose Gemini instead, configure the relevant Gemini API key in your local environment settings.

## ▶️ Run the Project

Start the application using **three separate VS Code terminals**. Run all commands from the project root, with the virtual environment activated in the terminals that run Python.

### Terminal 1 — Start Ollama

Run this first for local AI:

```powershell
ollama serve
```

Keep this terminal running while using the local Ollama assistant. If Ollama is already running as a Windows background service, it may already be listening; in that case, do not start a second server process.

### Terminal 2 — Start the FastAPI backend

```powershell
python -m uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

Keep this terminal running.

### Terminal 3 — Start the Flask web UI

```powershell
py app.py
```

Keep this terminal running.

### 🌐 Open in your browser

| Application | URL |
|---|---|
| Flask Web Interface | http://127.0.0.1:5000 |
| FastAPI API Documentation | http://127.0.0.1:8000/docs |
| FastAPI ReDoc | http://127.0.0.1:8000/redoc |

> **Using Gemini instead of Ollama?** Configure the Gemini API key as required by your local application settings. The Ollama terminal is not needed when the application is configured to use Gemini.

## 🔑 First Login

The **Main Admin** account is created from `BOOTSTRAP_ADMIN_EMAIL` and `BOOTSTRAP_ADMIN_PASSWORD` in `backend/.env` when the database is initialized for the first time.

1. Configure the bootstrap admin email and password in your local environment file.
2. Start the FastAPI backend.
3. Open the Flask web interface.
4. Sign in using the configured Main Admin credentials.

The SQLite database file defaults to `scms_ai.db` in the directory from which the FastAPI command is launched (normally the project root).

## ✉️ OTP, Email & SMS Configuration

### Email OTP (SMTP)

Configure these variables in `backend/.env` for real email delivery:

- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_USER`
- `SMTP_PASSWORD`
- `SMTP_FROM`

Gmail generally requires an **App Password**. Do not use or publish your normal Gmail password.

### Development OTP fallback

`DEV_SHOW_OTP=true` allows local development to return an OTP in the API response message if SMTP delivery fails.

Use this only for local testing. Set it to false before sharing or deploying the application:

```env
DEV_SHOW_OTP=false
```

### Optional SMS (Twilio)

Configure the following values to enable SMS delivery:

- `TWILIO_ACCOUNT_SID`
- `TWILIO_AUTH_TOKEN`
- `TWILIO_FROM_NUMBER`

Recipient phone numbers must include the country code. SMS is not sent unless valid Twilio credentials and recipient numbers are configured.

Delivery attempts and statuses are recorded in the notifications table. A queued or failed notification is not proof that a provider delivered the message.

## 🧠 AI Assistant Notes

- The assistant can use a local Ollama model or an optional Gemini API.
- Chat history is saved per user.
- Quick prompts and optional voice input/output are supported.
- PDF, DOCX, and TXT uploads are supported.
- Image preview is available. Image text extraction requires optional Tesseract to be installed on the machine.
- The AI assistant does not automatically modify official academic records. Use the relevant forms and APIs for official changes.
- Full vision-model image reasoning is not included in the current chat API.

## 🔒 Security & Important Limitations

SCMS-AI is a **functional local project foundation**, not a certified production ERP.

Before using real student data or exposing the application to the internet, carry out a security and deployment review. Important work includes:

- HTTPS and secure deployment configuration
- CSRF protection
- Stronger session and token management
- Institution-specific authorization and permission rules
- Rate limiting and input validation
- Database backups and recovery testing
- Audit logs and data-retention policies
- Secure handling of environment variables and third-party credentials
- Testing of email and SMS provider delivery

OTP/email/SMS delivery depends on valid provider configuration. Faculty and Admin workflows are intended for local demonstration and require institution-specific permissions and testing.

## 👨‍💻 Author

<div align="center">

### Aditya Raj

[![GitHub](https://img.shields.io/badge/GitHub-adityaraj150107--star-181717?style=for-the-badge&logo=github)](https://github.com/adityaraj150107-star)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-FFB000?style=for-the-badge&logo=googlechrome&logoColor=black)](https://adityaraj150107-star.github.io/Aditya_Raj_Portfolio/)

*Built to explore full-stack development, REST APIs, database-backed academic workflows, and AI integration.*

</div>

---

<div align="center">
  <sub>⭐ If you find this project useful for learning, feel free to explore and adapt it for your own practice.</sub>
</div>
