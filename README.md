# TalentLens AI 🎯

> **AI-Driven Recruitment Automation Platform**  
> Parse resumes, analyze GitHub profiles, and score candidates automatically.

![TalentLens AI](https://img.shields.io/badge/TalentLens-AI-6366f1?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?style=flat-square)
![React](https://img.shields.io/badge/React-18-61dafb?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-7-dc382d?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat-square)

---

## 🏗️ Architecture

```
talentlens/
├── backend/                  # FastAPI + Celery
│   ├── app/
│   │   ├── api/routes/       # REST endpoints
│   │   ├── core/             # Config, logging
│   │   ├── db/               # SQLAlchemy async
│   │   ├── models/           # DB models
│   │   ├── schemas/          # Pydantic schemas
│   │   ├── services/         # Parser, GitHub, Scoring
│   │   └── workers/          # Celery tasks
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example
├── frontend/                 # React + TypeScript
│   ├── src/
│   │   ├── components/       # Reusable UI
│   │   ├── pages/            # Route pages
│   │   ├── hooks/            # React hooks
│   │   ├── services/         # API layer
│   │   ├── types/            # TypeScript types
│   │   └── styles/           # SCSS modules
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
└── netlify.toml
```

---

## ⚡ Quick Start (Docker — Recommended)

### Prerequisites
- Docker + Docker Compose installed
- Git

```bash
# 1. Clone the repo
git clone https://github.com/yourusername/talentlens-ai.git
cd talentlens-ai

# 2. Set up environment
cp backend/.env.example backend/.env
# Edit backend/.env — add GITHUB_TOKEN for better GitHub API limits

# 3. Start everything
docker-compose up --build

# Services:
#   Frontend:  http://localhost:3000
#   Backend:   http://localhost:8000
#   API Docs:  http://localhost:8000/api/v1/docs
#   Flower:    http://localhost:5555  (Celery monitoring)
```

---

## 🛠️ Local Development (No Docker)

### Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment
cp .env.example .env
# Edit .env with your database and Redis URLs

# Start PostgreSQL (local or cloud)
# Start Redis (local or Upstash)

# Run FastAPI
uvicorn app.main:app --reload --port 8000

# In a NEW terminal, run Celery worker
celery -A app.workers.celery_app worker --loglevel=info --queues=resume_processing,github_api,default

# Optional: Flower dashboard
celery -A app.workers.celery_app flower --port=5555
```

### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Set API URL
echo "VITE_API_URL=http://localhost:8000" > .env.local

# Start dev server
npm run dev
# → http://localhost:3000
```

---

## 🌐 FREE Deployment Guide

### Frontend → Netlify (FREE)

```bash
# Method 1: Netlify CLI
npm install -g netlify-cli
cd frontend
npm run build
netlify deploy --prod --dir=dist

# Method 2: GitHub + Netlify (recommended, auto-deploy on push)
# 1. Push code to GitHub
# 2. Go to netlify.com → "Add new site" → "Import from Git"
# 3. Settings:
#    Base directory:  frontend
#    Build command:   npm run build
#    Publish dir:     dist
# 4. Environment variable:
#    VITE_API_URL = https://your-backend.railway.app
# 5. Deploy!
```

**Set environment variables in Netlify:**
```
VITE_API_URL = https://your-backend-url.com
```

---

### Backend → Railway (FREE tier)

Railway gives you a free PostgreSQL + Redis + FastAPI all in one place.

```bash
# 1. Install Railway CLI
npm install -g @railway/cli
railway login

# 2. From project root
railway init
railway add postgresql
railway add redis

# 3. Set environment variables in Railway dashboard:
#    DATABASE_URL      (auto-filled by Railway PostgreSQL plugin)
#    REDIS_URL         (auto-filled by Railway Redis plugin)
#    CELERY_BROKER_URL = $REDIS_URL
#    CELERY_RESULT_BACKEND = $REDIS_URL
#    GITHUB_TOKEN      = ghp_your_token
#    SECRET_KEY        = your-random-secret

# 4. Deploy
railway up
```

**Alternative — Render (FREE)**
```bash
# 1. Go to render.com → New Web Service
# 2. Connect GitHub repo
# 3. Settings:
#    Root Directory: backend
#    Build Command:  pip install -r requirements.txt
#    Start Command:  uvicorn app.main:app --host 0.0.0.0 --port $PORT
# 4. Add PostgreSQL + Redis services (free tier)
# 5. Set all env vars
```

---

### Full Free Stack Summary

| Service       | Platform     | Free Tier              |
|--------------|--------------|------------------------|
| Frontend     | **Netlify**  | 100GB bandwidth/month  |
| Backend API  | **Railway**  | $5 credit/month        |
| Database     | **Railway**  | 1GB PostgreSQL         |
| Redis        | **Upstash**  | 10K req/day free       |
| Celery Worker| **Railway**  | Same service           |

---

## 🔑 Environment Variables

```env
# Backend (.env)
DATABASE_URL=postgresql+asyncpg://user:pass@host:5432/dbname
REDIS_URL=redis://localhost:6379/0
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/1
GITHUB_TOKEN=ghp_your_personal_access_token  # Optional but recommended
SECRET_KEY=your-256-bit-random-secret
ALLOWED_ORIGINS=https://your-netlify-site.netlify.app

# Frontend (.env.local)
VITE_API_URL=https://your-backend.railway.app
```

---

## 📡 API Endpoints

| Method | Endpoint                         | Description                    |
|--------|----------------------------------|--------------------------------|
| POST   | `/api/v1/upload/resumes`         | Upload resume files            |
| GET    | `/api/v1/candidates`             | List candidates (paginated)    |
| GET    | `/api/v1/candidate/{id}`         | Get candidate detail           |
| GET    | `/api/v1/processing-status/{id}` | Real-time processing status    |
| GET    | `/api/v1/github-analysis/{user}` | Standalone GitHub analysis     |
| GET    | `/api/v1/candidates/export`      | Export CSV                     |
| GET    | `/api/v1/stats`                  | Platform statistics            |
| GET    | `/health`                        | Health check                   |

**API Docs:** `http://localhost:8000/api/v1/docs`

---

## 🧠 Scoring System

```
Overall Score = 
  Skills      × 30%  (skill breadth + senior skills bonus)
  Experience  × 25%  (years, company count, leadership)
  Education   × 15%  (degree level, institution prestige)
  GitHub      × 20%  (repos, stars, languages, account age)
  JD Match    × 10%  (keyword overlap with job description)
```

---

## 🔧 GitHub API Rate Limits

| Mode              | Rate Limit      |
|-------------------|-----------------|
| No token          | 60 req/hour     |
| With GITHUB_TOKEN | 5,000 req/hour  |

Get a free token at: [github.com/settings/tokens](https://github.com/settings/tokens)

---

## 📚 Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Backend    | Python, FastAPI, SQLAlchemy (async) |
| Queue      | Celery, Redis                       |
| Database   | PostgreSQL                          |
| Parsing    | pdfplumber, python-docx             |
| Frontend   | React 18, TypeScript, Vite          |
| Styling    | SCSS Modules                        |
| Animation  | Framer Motion                       |
| Charts     | Recharts                            |
| Deploy FE  | Netlify                             |
| Deploy BE  | Railway / Render                    |

---

## 🚀 Demo Checklist

- [ ] Upload a PDF resume
- [ ] Watch the real-time pipeline animation
- [ ] View candidate detail with GitHub charts
- [ ] Check score breakdown radar chart
- [ ] Export CSV
- [ ] Try the search & filter on candidates page

---

Made with ❤️ by the TalentLens team
