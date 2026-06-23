# 🤖 AI CV Analyzer

> **Production-ready full-stack application for AI-powered resume analysis, improvement, and career coaching.**

![AI CV Analyzer Banner](https://img.shields.io/badge/AI%20CV%20Analyzer-v1.0.0-7c3aed?style=for-the-badge&logo=robot&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.0-6DB33F?style=flat-square&logo=springboot)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 **JWT Authentication** | Secure register/login with BCrypt password hashing |
| 📄 **Resume Upload** | PDF and DOCX support with drag-and-drop |
| 🤖 **AI Analysis** | ATS score, skills extraction, keyword gaps, formatting issues |
| ✨ **AI Improvement** | AI-generated professional version of your resume |
| 📊 **Side-by-side Comparison** | Original vs improved resume with editable improved version |
| 📥 **PDF Export** | Download your improved resume as a professional PDF |
| 💬 **AI Chat Assistant** | Career guidance, interview prep, resume tips |
| 👤 **Admin Dashboard** | User management and system analytics |
| 🌙 **Dark/Light Mode** | Stunning dark UI with light mode toggle |
| 🔄 **Dual AI Provider** | OpenAI API or local LM Studio |

---

## 🏗️ Tech Stack

### Frontend
- **React 18** + **Vite** — Fast modern SPA
- **Tailwind CSS** — Utility-first styling with custom design system
- **Framer Motion** — Smooth animations and transitions
- **Zustand** — Lightweight state management
- **Axios** — HTTP client with JWT interceptors
- **Recharts** — Data visualization
- **React Dropzone** — File uploads
- **React Hook Form + Zod** — Form validation

### Backend
- **Spring Boot 3.2** (Java 17) — Production-ready REST API
- **Spring Security + JWT** — Stateless authentication
- **Spring Data JPA + Hibernate** — ORM with MySQL
- **Apache PDFBox** — PDF text extraction
- **Apache POI** — DOCX text extraction
- **iText 7** — Professional PDF generation
- **Spring Mail** — Email verification & password reset
- **SpringDoc OpenAPI** — Swagger API documentation

### Infrastructure
- **MySQL 8.0** — Primary database
- **Docker Compose** — Multi-container orchestration

---

## 🚀 Quick Start

### Prerequisites

- Java 17+ (JDK)
- Maven 3.9+
- Node.js 18+
- MySQL 8.0 (or Docker)

---

### Option A: Local Development (without Docker)

#### 1. Clone and configure

```bash
git clone <your-repo-url>
cd "CV Analyzer"
cp .env.example .env
# Edit .env with your values
```

#### 2. Start MySQL

Make sure MySQL is running on port 3306. Create the database:

```sql
CREATE DATABASE IF NOT EXISTS cv_analyzer;
```

#### 3. Start the Backend

```bash
cd backend

# Set environment variables (or create a .env file)
# On Windows PowerShell:
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_password"
$env:AI_PROVIDER="openai"
$env:OPENAI_API_KEY="sk-your-key"

# Run
mvn spring-boot:run
```

Backend will start at **http://localhost:8080**  
Swagger UI: **http://localhost:8080/swagger-ui.html**

#### 4. Start the Frontend

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Frontend will start at **http://localhost:5173**

---

### Option B: Docker Compose (Recommended)

```bash
# Copy and configure environment
cp .env.example .env
# Edit .env with your credentials

# Start all services (MySQL + Backend + Frontend)
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

Services will be available at:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8080
- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **MySQL**: localhost:3306

---

## ⚙️ Environment Variables

Create a `.env` file in the project root (copy from `.env.example`):

```env
# Database
DB_USERNAME=root
DB_PASSWORD=your_password

# JWT (must be 32+ characters)
JWT_SECRET=your_super_secret_jwt_key_here

# AI Provider: 'openai' or 'lmstudio'
AI_PROVIDER=openai

# OpenAI (if using OpenAI)
OPENAI_API_KEY=sk-your-openai-key
OPENAI_MODEL=gpt-4o-mini

# LM Studio (if using local LLM)
LMSTUDIO_BASE_URL=http://localhost:1234/v1
LMSTUDIO_MODEL=your-local-model-name

# Email (for verification & password reset)
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your@gmail.com
MAIL_PASSWORD=your_app_password
```

---

## 🤖 AI Provider Configuration

### Using OpenAI

1. Get your API key from [platform.openai.com](https://platform.openai.com)
2. Set `AI_PROVIDER=openai` and `OPENAI_API_KEY=sk-...`
3. Optionally set `OPENAI_MODEL=gpt-4o-mini` (default) or `gpt-4o`

### Using LM Studio (Local LLM)

1. Download [LM Studio](https://lmstudio.ai)
2. Download a model (e.g., Llama 3, Mistral, Phi-3)
3. Start the local server in LM Studio (default: `http://localhost:1234`)
4. Set:
   ```env
   AI_PROVIDER=lmstudio
   LMSTUDIO_BASE_URL=http://localhost:1234/v1
   LMSTUDIO_MODEL=your-loaded-model-name
   ```
5. Check status: `GET http://localhost:8080/api/ai/status`

> **Note**: LM Studio uses an OpenAI-compatible API, so the integration is seamless.

### Fallback Logic

If the configured provider is unavailable, the system will:
1. Try the configured provider
2. Fall back to OpenAI if LM Studio is unreachable
3. Log a warning and return a graceful error message if both fail

---

## 📁 Project Structure

```
CV Analyzer/
├── frontend/                   # React + Vite + Tailwind
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/             # LoadingSpinner, Modal, SkeletonLoader
│   │   │   ├── layout/         # Navbar, Sidebar, AppLayout
│   │   │   ├── auth/           # ProtectedRoute, AdminRoute
│   │   │   ├── resume/         # FileUploadZone
│   │   │   ├── analysis/       # ATSScoreRing, SkillBadge, AnalysisCard
│   │   │   ├── chat/           # ChatBubble, ChatInput
│   │   │   └── dashboard/      # StatsCard, RecentActivity
│   │   ├── pages/
│   │   │   ├── auth/           # Login, Register, ForgotPassword, Reset, Verify
│   │   │   ├── LandingPage.jsx
│   │   │   ├── DashboardPage.jsx
│   │   │   ├── UploadPage.jsx
│   │   │   ├── ResumesPage.jsx
│   │   │   ├── AnalysisPage.jsx
│   │   │   ├── AnalysisHistoryPage.jsx
│   │   │   ├── ImproveResumePage.jsx
│   │   │   ├── ChatPage.jsx
│   │   │   └── AdminPage.jsx
│   │   ├── services/           # API service modules
│   │   ├── store/              # Zustand stores (auth, theme)
│   │   └── utils/              # Helpers
│   ├── .env.example
│   ├── tailwind.config.js
│   ├── vite.config.js
│   ├── Dockerfile
│   └── nginx.conf
│
├── backend/                    # Spring Boot 3.x
│   ├── src/main/java/com/cvanalyzer/
│   │   ├── controller/         # REST controllers
│   │   ├── service/
│   │   │   └── ai/             # AIProvider interface + implementations
│   │   ├── repository/         # JPA repositories
│   │   ├── entity/             # JPA entities
│   │   ├── dto/                # Request/Response DTOs
│   │   ├── security/           # JWT, UserDetails
│   │   ├── config/             # Security, Swagger, AI, Jackson
│   │   ├── exception/          # Global exception handler
│   │   └── util/               # PDF generator, file extractor
│   ├── src/main/resources/
│   │   ├── application.properties
│   │   └── schema.sql          # Reference MySQL schema
│   ├── Dockerfile
│   └── pom.xml
│
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 🗄️ Database Schema

Seven tables are auto-created by Hibernate on first run:

| Table | Description |
|---|---|
| `users` | User accounts with BCrypt passwords |
| `roles` | ROLE_USER, ROLE_ADMIN |
| `user_roles` | Many-to-many junction table |
| `resumes` | Uploaded resume files + extracted text |
| `analyses` | AI analysis results per resume |
| `improved_resumes` | AI-improved resume content |
| `chat_history` | Chat messages and AI responses |
| `password_reset_tokens` | Secure one-time password reset tokens |

---

## 🔗 API Endpoints

Full documentation available at **http://localhost:8080/swagger-ui.html**

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register new user |
| POST | `/api/auth/login` | Public | Login, returns JWT |
| POST | `/api/auth/forgot-password` | Public | Send reset email |
| POST | `/api/auth/reset-password` | Public | Reset with token |
| GET | `/api/auth/verify-email?token=` | Public | Verify email |
| POST | `/api/resumes/upload` | JWT | Upload PDF/DOCX |
| GET | `/api/resumes` | JWT | List user resumes |
| GET | `/api/resumes/{id}/download` | JWT | Download resume file |
| DELETE | `/api/resumes/{id}` | JWT | Delete resume |
| POST | `/api/analyses` | JWT | Analyze a resume |
| GET | `/api/analyses` | JWT | Analysis history |
| GET | `/api/analyses/{id}` | JWT | Get analysis detail |
| POST | `/api/improved-resumes/improve/{analysisId}` | JWT | AI-improve resume |
| GET | `/api/improved-resumes/{id}` | JWT | Get improved resume |
| PUT | `/api/improved-resumes/{id}` | JWT | Edit improved content |
| GET | `/api/improved-resumes/{id}/pdf` | JWT | Download as PDF |
| POST | `/api/chat/message` | JWT | Send chat message |
| GET | `/api/chat/history` | JWT | Get chat history |
| DELETE | `/api/chat/history` | JWT | Clear chat history |
| GET | `/api/ai/status` | Public | Check AI provider status |
| GET | `/api/admin/stats` | Admin | System stats |
| GET | `/api/admin/users` | Admin | All users list |

---

## 👑 Admin Access

The **first user to register** automatically receives admin privileges.
All subsequent users get the `ROLE_USER` role.

Admin panel is accessible at `/admin` in the frontend.

---

## 📧 Email Setup (Gmail)

1. Enable 2-factor authentication on your Google account
2. Go to [App Passwords](https://myaccount.google.com/apppasswords)
3. Create an App Password for "Mail"
4. Use that password as `MAIL_PASSWORD` in your `.env`

> **Note**: Email features (verification, password reset) are optional. The app works without them — emails fail silently.

---

## 🛠️ Development Tips

### Hot Reload
Both backend (Spring DevTools) and frontend (Vite HMR) support hot reload during development.

### Skipping Email in Dev
Leave `MAIL_USERNAME` and `MAIL_PASSWORD` empty. Email errors are caught and logged as warnings — the app continues to work.

### Database Reset
```bash
# Drop and recreate schema
mysql -u root -p -e "DROP DATABASE cv_analyzer; CREATE DATABASE cv_analyzer;"
# Restart backend — Hibernate will recreate all tables
```

### Testing AI Integration
Use the AI status endpoint to verify your provider:
```bash
curl http://localhost:8080/api/ai/status
```

---

## 🐳 Docker Commands

```bash
# Build and start all services
docker-compose up -d --build

# View backend logs
docker-compose logs -f backend

# View frontend logs
docker-compose logs -f frontend

# Restart a single service
docker-compose restart backend

# Stop all services
docker-compose down

# Stop and remove volumes (DELETES database data!)
docker-compose down -v
```

---

## 🔒 Security Notes

- Passwords hashed with BCrypt (strength 10)
- JWT tokens expire in 24 hours
- File uploads validated for type (PDF/DOCX) and size (max 10MB)
- CORS configured for frontend origin only
- Admin endpoints require `ROLE_ADMIN`
- Spring Security CSRF disabled (stateless JWT API)

---

## 📄 License

MIT License — feel free to use this project for personal or commercial purposes.

---

## 🙏 Acknowledgements

- [Spring Boot](https://spring.io/projects/spring-boot)
- [React](https://react.dev)
- [iText 7](https://itextpdf.com)
- [Apache PDFBox](https://pdfbox.apache.org)
- [LM Studio](https://lmstudio.ai)
- [OpenAI](https://openai.com)
