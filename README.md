<h1 align="center">🇮🇳 BharatAssist AI — AI-Powered Government Schemes Assistant</h1>

<p align="center">
  <strong>Full-stack AI platform helping Indian citizens discover, verify eligibility for, and apply to government welfare schemes using voice, documents, and an ML safety guard.</strong>
</p>

<p align="center">
  <a href="https://github.com/harshgupta024/AI-Powered-Government-Schemes-Assistant/actions/workflows/ci.yml">
    <img src="https://github.com/harshgupta024/AI-Powered-Government-Schemes-Assistant/actions/workflows/ci.yml/badge.svg" alt="CI" />
  </a>
  <img src="https://img.shields.io/badge/Next.js-16-black?logo=next.js" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/FastAPI-Python%203.11-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/scikit--learn-ML%20Safety%20Guard-F7931E?logo=scikit-learn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white" alt="Docker" />
</p>

---

## 📌 Overview

**BharatAssist AI** combines rule-based eligibility matching, multilingual voice interaction, document OCR extraction, interactive data visualizations, automated PDF application generation, and an in-house **ML Safety & Language Guard** trained on [IndicGuard](https://huggingface.co/datasets/l3cube-pune/IndicGuard).

### Core Modules

| Feature | Description |
|---|---|
| **SchemeMatch AI** | Reverse eligibility engine — matches user demographics, income, state, occupation, and category against government schemes with criterion-by-criterion scoring |
| **VoiceScheme AI** | Multilingual voice and chat assistant supporting Hindi, English, and Hinglish queries via Web Speech API and FastAPI inference |
| **VisualScheme AI** | Interactive dashboards, comparison charts, and benefit breakdowns powered by Recharts |
| **FormFriend AI** | Pre-fills government scheme application forms and exports downloadable PDFs via jsPDF / ReportLab |
| **ML Safety Guard** | Dual Linear SVM pipeline (character 2–4 gram TF-IDF) for 12-language detection (`99.86%` test accuracy) and prompt safety moderation (`allow` / `review` / `block`) |

---

## 🛠️ Tech Stack

<p>
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,python,fastapi,sklearn,docker,githubactions" alt="Tech Stack" />
</p>

### Frontend (`frontend/`)
- **Next.js 16** (App Router) & **React 19** with **TypeScript**
- **Tailwind CSS v4** — responsive dark glassmorphism UI
- **Framer Motion** — UI transitions and animations
- **Recharts** — eligibility & benefit analytics charts
- **jsPDF** & **html2canvas** — client-side PDF form export and shareable snapshots
- **Web Speech API** — browser-native speech recognition and text-to-speech

### Backend (`backend/`)
- **FastAPI** & **Pydantic** (Python 3.11) — REST API with Swagger UI (`/docs`)
- **Tesseract (`pytesseract`)** & **Pillow** — document OCR profile extraction
- **SpeechRecognition** & **pydub** — audio transcription endpoint
- **ReportLab** — server-side PDF application generation
- **scikit-learn** — runtime inference for the ML language & safety guard

### Machine Learning (`ml/`)
- **scikit-learn**, **pandas**, **numpy**, **TensorFlow/Keras** — training and benchmarking 5 classical models + 2 Keras neural networks (MLP & char-CNN)
- **Dataset:** [IndicGuard](https://huggingface.co/datasets/l3cube-pune/IndicGuard) (L3Cube Pune, CC-BY-4.0) + curated in-domain government-scheme prompts (`ml/data/domain/`)
- **Notebooks & Reports:** reproducible EDA, model comparison, and deep learning evaluation in `ml/notebooks/` and `ml/reports/`

---

## 🎯 Application Routes & API Endpoints

### Frontend Routes
| Route | Description |
|---|---|
| `/` | Landing page and platform overview |
| `/onboard` | Citizen onboarding via form, voice, or document upload |
| `/dashboard` | Personalized eligibility results and match scores |
| `/schemes` | Searchable, filterable government schemes catalogue |
| `/voice` | VoiceScheme AI multilingual conversational assistant |
| `/visual` | VisualScheme AI charts and benefit analytics |
| `/demo-comparisons` | Side-by-side scheme comparison view |
| `/form` | FormFriend AI auto-filled application & PDF export |

### Backend Endpoints
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Service health check |
| `GET` | `/schemes` | List all government schemes |
| `POST` | `/schemes/match` | Match user profile to eligible schemes |
| `POST` | `/profile/extract` | Extract profile fields from uploaded documents via OCR |
| `POST` | `/voice/transcribe` | Transcribe uploaded audio to text |
| `POST` | `/voice/respond` | Generate scheme assistant response (moderated by ML Safety Guard) |
| `POST` | `/form/generate` | Generate a pre-filled PDF application |
| `POST` | `/moderate` | Run ML safety classification (`allow` / `review` / `block`) |
| `POST` | `/detect-language` | Detect input language across 12 Indian languages |

---

## 🏛️ Scheme Coverage

| Scheme | Category | Benefit |
|---|---|---|
| **PM-KISAN** | Agriculture | ₹6,000 / year |
| **Ayushman Bharat (PM-JAY)** | Health | ₹5 Lakh / year health cover |
| **Kisan Credit Card (KCC)** | Agriculture | Up to ₹3 Lakh credit |
| **PM Vishwakarma** | Skill & Artisans | Training, ₹15,000 toolkit & collateral-free loan |
| **National Scholarship Portal (NSP)** | Education | Up to ₹75,000 / year |
| **TN BC Scholarship** | Education | ₹12,000 / year |
| **Pradhan Mantri Awas Yojana (PMAY)** | Housing | Up to ₹2.5 Lakh subsidy |
| **Sukanya Samriddhi Yojana** | Women & Child | 8.2% interest savings scheme |

---

## ⚡ Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/harshgupta024/AI-Powered-Government-Schemes-Assistant.git
cd AI-Powered-Government-Schemes-Assistant
```

### 2. Frontend (Next.js)
```bash
cd frontend
npm install
npm run dev
```
Open **http://localhost:3000**

*(Optional)* Configure `frontend/.env.local`:
```env
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000
```

### 3. Backend (FastAPI + ML Safety Guard)
```bash
cd backend
python -m venv venv
venv\Scripts\activate      # Windows
# source venv/bin/activate # Linux/macOS
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
Interactive API docs: **http://localhost:8000/docs**

### 4. Docker (Backend)
```bash
docker build -t bharatassist-backend .
docker run -p 8000:8000 bharatassist-backend
```

### 5. Run Tests
```bash
# Backend safety guard tests
cd backend
pytest -q test_safety_guard.py

# ML package unit tests
cd ../ml
pip install -r requirements-dev.txt
pytest -q
```

---

## 📂 Project Structure

```text
AI-Powered-Government-Schemes-Assistant/
├── .github/workflows/ci.yml   # GitHub Actions CI (backend, ML tests, Docker, frontend build)
├── backend/                   # FastAPI application, schemes data, and safety guard runtime
├── frontend/                  # Next.js 16 + TypeScript + Tailwind CSS v4 web app
├── ml/                        # Data pipelines, training scripts, notebooks, tests, and trained models
├── Dockerfile                 # Container image for FastAPI backend + ML guard
└── README.md
```

---

## 👨‍💻 Author

**Harsh Gupta** ([@harshgupta024](https://github.com/harshgupta024))  
*M.Tech CSE Student at SRM Institute of Science and Technology*  
*Full Stack Software Engineer | Data Science Enthusiast | AI & Cloud Developer*

- Built as part of the **21CSE746P** ML & Full-Stack coursework project.
- Explore more projects on GitHub: [github.com/harshgupta024](https://github.com/harshgupta024)
