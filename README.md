<div align="center">

# 🎓 Smart College Management System (SCMS-AI)
### AI-Powered College Administration & Academic Management Platform

**A unified college management platform for students, faculty, and administrators — with academic workflows, role-based dashboards, notifications, and an integrated AI assistant.**

<p>
  <a href="https://github.com/adityaraj150107-star/SCMS-AI">
    <img src="https://img.shields.io/badge/Project-SCMS--AI-6C5CE7?style=for-the-badge&logo=github&logoColor=white" alt="SCMS-AI">
  </a>
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-Web%20UI-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/FastAPI-REST%20API-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Ollama-Local%20AI-222222?style=for-the-badge" alt="Ollama">
  <img src="https://img.shields.io/badge/Gemini-Cloud%20AI-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Gemini">
</p>

</div>

An AI-powered **Smart College Management System** designed to manage academic activities, student and faculty workflows, administration, and AI-assisted support through a single platform.

The project combines a **Flask web interface, FastAPI REST API, SQLite database, and AI integration** to provide role-based functionality for students, faculty members, and administrators. The AI assistant can use a local language model through **Ollama** or the optional **Google Gemini API**.

## 🖥️ Application Screenshots

The screenshots below show the actual SCMS-AI application interface. Each screen is displayed directly from the repository in a clean, bordered gallery layout.

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Overview Dashboard</strong><br><br>
      <img src="https://raw.githubusercontent.com/adityaraj150107-star/SCMS-AI/main/docs/screenshot/Overview_Dashboard.png" alt="SCMS-AI Overview Dashboard" width="100%">
    </td>
    <td width="50%" align="center">
      <strong>Notice Dashboard</strong><br><br>
      <img src="https://raw.githubusercontent.com/adityaraj150107-star/SCMS-AI/main/docs/screenshot/Notice_Dashboard.png" alt="SCMS-AI Notice Dashboard" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Assignments, Timetables & Notifications</strong><br><br>
      <img src="https://raw.githubusercontent.com/adityaraj150107-star/SCMS-AI/main/docs/screenshot/Assignment_Timetables_Notification.png" alt="SCMS-AI Assignments Timetables and Notifications" width="100%">
    </td>
    <td width="50%" align="center">
      <strong>SCMS-AI Assistant</strong><br><br>
      <img src="https://raw.githubusercontent.com/adityaraj150107-star/SCMS-AI/main/docs/screenshot/SCMS_AI_Agents.png" alt="SCMS-AI Assistant Interface" width="100%">
    </td>
  </tr>
</table>

<p align="center">
  <sub>SCMS-AI — Student, Faculty, Administration and AI-powered academic workspace</sub>
</p>

## 🚀 Features

* 🔐 **Authentication & User Management**
  * Student and faculty account registration and sign in.
  * OTP-based account verification.
  * Role-based access for Student, Faculty, and Main Admin.
  * Admin options to create users, update roles, and activate or deactivate accounts.

* 🎓 **Academic Management**
  * Manage courses, semesters, and subjects.
  * Student enrollment workflows.
  * Attendance and marks management.
  * Assignment creation and student submissions.
  * Timetable and academic notices.

* 📢 **Notifications**
  * Role-targeted notifications.
  * Email OTP and email notifications through configurable SMTP settings.
  * Optional SMS notifications through Twilio.

* 🤖 **AI-Powered Assistant**
  * AI chat interface with conversation history stored per user.
  * Local AI model support through **Ollama**.
  * Optional cloud AI integration through **Google Gemini API**.
  * Quick prompts and optional voice input/output.
  * PDF, DOCX, and TXT document upload support.
  * Image preview and optional Tesseract OCR support.

* 📊 **Role-Based Dashboard**
  * Separate dashboard experiences for students, faculty, and administrators.
  * Dashboard counters and sidebar navigation.
  * Responsive web interface.

* 🗄️ **Database Management**
  * SQLite database for application data.
  * Backend database and service modules.
  * Academic and user information handled through the application backend.

## 🏗️ Project Architecture

The application uses Flask for the web interface and FastAPI for backend API operations. The backend connects to SQLite and provides authentication, academic, notification, and AI routes.

```text
                  ┌─────────────────────────────┐
                  │       Student / Faculty    │
                  │          / Admin           │
                  └──────────────┬──────────────┘
                                 │
                                 ▼
                  ┌─────────────────────────────┐
                  │       Flask Web UI          │
                  │     Frontend Interface      │
                  └──────────────┬──────────────┘
                                 │
                                 ▼
                  ┌─────────────────────────────┐
                  │       FastAPI Backend       │
                  │        REST API             │
                  └──────────────┬──────────────┘
                                 │
             ┌───────────────────┼────────────────────┐
             ▼                   ▼                    ▼
    ┌────────────────┐  ┌────────────────┐  ┌────────────────┐
    │ Authentication │  │ Academic       │  │ Notifications  │
    │ & User Roles   │  │ Management     │  │ Services       │
    └───────┬────────┘  └───────┬────────┘  └───────┬────────┘
            │                   │                    │
            └───────────────────┼────────────────────┘
                                │
                                ▼
                  ┌─────────────────────────────┐
                  │       SQLite Database       │
                  │         scms_ai.db          │
                  └─────────────────────────────┘

                                 │
                                 ▼
                  ┌─────────────────────────────┐
                  │       AI Assistant Route    │
                  └──────────────┬──────────────┘
                                 │
                    ┌────────────┴────────────┐
                    ▼                         ▼
          ┌──────────────────┐      ┌──────────────────┐
          │      Ollama      │      │  Google Gemini   │
          │   Local LLM      │      │   Cloud AI       │
          └──────────────────┘      └──────────────────┘

        Optional notification integrations: SMTP Email / Twilio SMS
```

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Python 3.11+** | Core programming language |
| **Flask** | Web application interface |
| **FastAPI** | Backend REST API |
| **HTML** | Frontend page structure |
| **CSS** | Interface styling and responsive layout |
| **JavaScript** | Frontend interactions |
| **SQLite3** | Application database |
| **Ollama** | Local AI model execution |
| **Google Gemini API** | Optional cloud AI integration |
| **SMTP** | Email OTP and notifications |
| **Twilio** | Optional SMS notifications |
| **Tesseract OCR** | Optional text extraction from images |
| **Uvicorn** | FastAPI application server |

## 📁 Project Structure

```text
SCMS-AI/
│
├── app.py
├── README.md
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
├── frontend/
│   ├── static/
│   │   ├── app.js
│   │   ├── style.css
│   │   └── campus-hero.png
│   │
│   └── templates/
│       ├── index.html
│       ├── dashboard.html
│       ├── signup.html
│       └── verify.html
│
└── scms_ai.db
```

> The SQLite database file may be generated locally when the application runs. The exact runtime files can vary depending on local setup.

## ⚙️ How It Works

### 1. User Registration and Login

Students and faculty members can create accounts or sign in through the Flask web interface. The configured verification flow can use OTP verification.

### 2. Role-Based Access

After authentication, the application provides access according to the user's role:

* **Student:** Access student-facing academic features and relevant information.
* **Faculty:** Work with supported academic workflows such as attendance, marks, assignments, and related activities.
* **Main Admin:** Manage users, roles, account status, and administrative workflows.

### 3. Academic Management

The application uses backend API routes to handle supported academic operations, including courses, semesters, subjects, enrollment, attendance, marks, assignments, submissions, timetables, and notices.

### 4. AI Assistant

The AI route connects to the configured provider:

* **Ollama** for a locally running language model.
* **Google Gemini API** for optional cloud-based AI.

The assistant supports chat interactions and the configured document-related features.

### 5. Notifications

The notification service can use SMTP for email and Twilio for SMS when the relevant provider credentials are configured.

### 6. Database Storage

Application data is stored using SQLite through the backend database layer.

## 🎓 Main System Modules

### Student Module

The student-facing experience provides access to the academic features enabled for the student role, including relevant enrollment, attendance, marks, assignments, timetable, notices, and AI assistant functionality.

### Faculty Module

The faculty-facing experience supports the academic workflows available to faculty, including attendance, marks, assignments, submissions, and related academic information.

### Main Admin Module

The Main Admin can manage application users, update user roles, activate or deactivate accounts, and access administrative features.

### AI Assistant Module

The AI assistant provides a chat experience with per-user conversation history. It can use Ollama locally or the optional Gemini API. Document upload and optional OCR capabilities are also included in the project.

## 🧠 AI Model Support

SCMS-AI supports **local and cloud AI provider configurations**.

### Local AI — Ollama

Ollama can run supported language models locally on your computer.

Install Ollama from the official website:

https://ollama.com/

Start the Ollama service:

```bash
ollama serve
```

Download the example model:

```bash
ollama pull llama3.2
```

You can use another supported Ollama model if you update the application configuration accordingly and your computer has sufficient resources.

### Cloud AI — Google Gemini

The project also supports optional Google Gemini API integration.

1. Create an API key through Google AI Studio.
2. Add the key to the backend environment configuration.
3. Make sure the selected Gemini model and related settings match the backend configuration.

Example environment entry:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

> Keep API keys private. Never commit real credentials to GitHub.

## 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/adityaraj150107-star/SCMS-AI.git
```

### 2. Move Into the Project

```bash
cd SCMS-AI
```

### 3. Create a Virtual Environment

#### Windows

```powershell
py -3.11 -m venv .venv
```

#### Linux/macOS

```bash
python3 -m venv .venv
```

### 4. Activate the Virtual Environment

#### Windows PowerShell

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks script activation, run this in the current terminal and activate again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

#### Windows Command Prompt

```cmd
.venv\Scripts\activate
```

#### Linux/macOS

```bash
source .venv/bin/activate
```

### 5. Install Dependencies

Install the backend dependencies from the project root:

```bash
pip install -r backend/requirements.txt
```

## 🔑 Environment Variables

Create a local `backend/.env` file using the example configuration.

#### Windows PowerShell

```powershell
Copy-Item backend\.env.example backend\.env
```

Open `backend/.env` and configure the values required by the integrations you want to use.

Common configuration variables include:

```env
FLASK_SECRET_KEY=replace_with_a_strong_secret
JWT_SECRET=replace_with_a_strong_secret

BOOTSTRAP_ADMIN_EMAIL=admin@example.com
BOOTSTRAP_ADMIN_PASSWORD=replace_with_a_secure_password

DEV_SHOW_OTP=false

SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASSWORD=
SMTP_FROM=

TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_FROM_NUMBER=

GEMINI_API_KEY=
```

| Variable | Purpose |
|---|---|
| `FLASK_SECRET_KEY` | Flask session secret |
| `JWT_SECRET` | Backend JWT-related secret |
| `BOOTSTRAP_ADMIN_EMAIL` | Initial admin email configuration |
| `BOOTSTRAP_ADMIN_PASSWORD` | Initial admin password configuration |
| `DEV_SHOW_OTP` | Local development OTP fallback |
| `SMTP_HOST` | SMTP server hostname |
| `SMTP_PORT` | SMTP server port |
| `SMTP_USER` | SMTP account username |
| `SMTP_PASSWORD` | SMTP password or app password |
| `SMTP_FROM` | Email sender address |
| `TWILIO_ACCOUNT_SID` | Twilio account identifier |
| `TWILIO_AUTH_TOKEN` | Twilio authentication token |
| `TWILIO_FROM_NUMBER` | Twilio sender number |
| `GEMINI_API_KEY` | Optional Gemini API key |

> Use the exact variable names and expected values from `backend/.env.example` and the backend configuration. The example above is a configuration guide, not a replacement for the supplied example file.

> **Important:** `DEV_SHOW_OTP=true` is intended only as a local development fallback. Disable it before sharing or deploying the application. Do not upload your real `.env` file or credentials.

## ▶️ Run the Application

Start the backend and web interface in separate terminals from the **SCMS-AI project root**.

### 1. Start FastAPI Backend

```powershell
python -m uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

FastAPI API documentation:

* Swagger UI: http://127.0.0.1:8000/docs
* ReDoc: http://127.0.0.1:8000/redoc

### 2. Start Flask Web Application

Open a second terminal, activate the same virtual environment, and run:

```powershell
py app.py
```

Open the application in your browser:

http://127.0.0.1:5000

### 3. Start Ollama (Optional)

If you are using the local AI provider, make sure Ollama is installed and running:

```bash
ollama serve
```

If the model is not installed yet:

```bash
ollama pull llama3.2
```

## 🖥️ Example Workflow

```text
Open SCMS-AI Web Application
             ↓
       Sign In / Sign Up
             ↓
      Verify Account (if enabled)
             ↓
       Identify User Role
             ↓
   Student / Faculty / Main Admin
             ↓
       Access Role Dashboard
             ↓
 ┌───────────┼──────────────┐
 ▼           ▼              ▼
Academic   Notifications   AI Assistant
Features   Email / SMS     Ollama / Gemini
 └───────────┼──────────────┘
             ↓
       Backend API Routes
             ↓
        SQLite Database
```

## 📊 Example System Capabilities

The following are examples of the types of information and workflows supported by the application:

```text
User Role: Student

Available academic areas:
- Enrollment
- Attendance
- Marks
- Assignments and submissions
- Timetable
- Academic notices

AI Assistant:
- Ask questions through the chat interface
- Use the configured AI provider
- Upload supported documents

Note:
The actual dashboard content and available actions depend
on the signed-in user's role and application configuration.
```

## 🎯 Use Cases

This project can be useful for:

* 🎓 College and university academic workflow demonstrations
* 👨‍🎓 Student academic information access
* 👩‍🏫 Faculty academic workflow management
* 🏫 College administration demonstrations
* 📢 Academic notices and notifications
* 🤖 AI-assisted student support and document workflows
* 💻 Learning Flask and FastAPI integration
* 🗄️ Learning database-backed application development

## 🌟 Why This Project?

College workflows often involve multiple academic and administrative activities. SCMS-AI brings supported workflows into one application and combines them with role-based access and an AI assistant.

The project demonstrates how a web interface, REST API, database, notification services, and AI providers can work together in a modular application.

The goal is to provide a useful academic project and a foundation for further development—not to claim that it replaces a college's official ERP or institutional records system.

## 🔮 Future Improvements

* [ ] Add automated tests for API routes and academic workflows
* [ ] Expand reports and academic analytics
* [ ] Improve deployment and production configuration
* [ ] Add more configurable role permissions
* [ ] Improve audit logging and administrative reporting
* [ ] Expand AI assistant capabilities
* [ ] Add additional notification integrations
* [ ] Improve accessibility and user experience

## ⚠️ Disclaimer

SCMS-AI is an academic and local-development project.

It is **not a certified production ERP system**. Before using it with real institutional data, review and strengthen authentication, authorization, HTTPS, CSRF protection, session and token handling, rate limiting, audit logging, backups, and data-retention policies.

AI-generated responses may be inaccurate and must be checked. The AI assistant should not be treated as an authority for official academic decisions and does not automatically modify official academic records. Email and SMS features require valid provider configuration.

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

Suggestions, feedback, and improvements are welcome!

---

<p align="center">
  Developed by <strong>Aditya Raj</strong><br>
  <a href="https://github.com/adityaraj150107-star">GitHub</a> ·
  <a href="https://adityaraj150107-star.github.io/Aditya_Raj_Portfolio/">Portfolio</a>
</p>
