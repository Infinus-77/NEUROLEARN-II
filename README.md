<div align="center">

# 🧠 NeuroLearn

### AI-Based Cognitive Gaming & Memory Assistance Platform for Elderly Dementia Patients

**SIH26003 · Ministry of Development of North Eastern Region (MDoNER)**

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![Firebase](https://img.shields.io/badge/Firebase-RTDB%20%2F%20Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](LICENSE)
[![PWA](https://img.shields.io/badge/PWA-Enabled-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)](#progressive-web-app-pwa)

</div>

---

## 📋 Table of Contents

- [About the Project](#about-the-project)
- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [User Roles & Authentication](#user-roles--authentication)
- [Cognitive Games](#cognitive-games)
- [AI Memory Companion](#ai-memory-companion)
- [RAG Engine](#rag-engine)
- [Cognitive Scoring & Alerts](#cognitive-scoring--alerts)
- [Multilingual Support](#multilingual-support)
- [Text-to-Speech (TTS)](#text-to-speech-tts)
- [Email Notifications](#email-notifications)
- [Progressive Web App (PWA)](#progressive-web-app-pwa)
- [Deployment](#deployment)
- [API Endpoints](#api-endpoints)
- [Database Schema](#database-schema)
- [License](#license)
- [Team](#team)

---

## About the Project

NeuroLearn is an AI-powered cognitive care platform designed specifically for elderly dementia patients in India, with a particular focus on North-East India. The platform combines culturally-rooted therapeutic games, an AI reminiscence therapy companion, and real-time cognitive monitoring to assist patients, caregivers, and doctors in managing dementia care.

The application implements a **three-stakeholder model** — patients interact with dementia-friendly interfaces, caregivers manage patient profiles and monitor cognitive health remotely, and doctors access clinical dashboards with cognitive trend analytics and emailable reports.

---

## Problem Statement

> **SIH26003 — Ministry of Development of North Eastern Region (MDoNER)**

Dementia is a growing concern among the elderly population in India, particularly in the North-East region. Existing solutions are either too generic, lack cultural relevance, or are inaccessible to non-English-speaking elderly users. NeuroLearn addresses these gaps by providing:

- **Culturally localized** cognitive games featuring NE Indian motifs (Gamosa, Kopou Orchid, Bihu Dance)
- **Multilingual accessibility** across 6 regional languages spoken in NE India
- **Dementia-friendly UX** with PIN-based login, large touch targets, and simplified navigation
- **AI-driven personalization** that adapts game difficulty based on patient performance
- **Caregiver and doctor involvement** through real-time dashboards, alerts, and cognitive reports

---

## Key Features

### 🎮 Cognitive Games
- **Mukh Chinibo (Face Recognition)** — 5-mode family photo recognition game using caregiver-uploaded photos with text options, relationship matching, image grids, lineups, and yes/no modes
- **Bihu Rang (Pattern Recall)** — Sequential pattern memory game using NE India cultural motifs (Gamosa, Kopou Orchid, Elephant, Peacock, Bamboo, Fish) with SVG-rendered icons
- **Bagh-Baak (Tiger Hunt)** — Traditional NE Indian strategy board game (client-side)
- **Adaptive difficulty** — Automatically adjusts between easy/medium/hard based on the last 3 game performances

### 🤖 AI Memory Companion
- Reminiscence therapy chatbot powered by Groq/OpenRouter LLMs
- Responds entirely in the patient's preferred language
- Uses RAG (Retrieval-Augmented Generation) to access caregiver-provided notes about medications, family, routines, and item locations
- Maintains conversation history (last 10 messages) for contextual responses
- Culturally aware — references regional festivals, foods, and landmarks

### 🧪 Mini-Cog Assessment
- Clinically-based cognitive screening during patient onboarding
- 3-word recall test with culturally resonant words in 6 languages
- Clock drawing score (0–2)
- Generates a composite score (0–5) and suggests dementia stage: MCI, Mild, Moderate, or Severe

### 📊 Cognitive Tracking & Dashboards
- **Patient Dashboard** — Daily exercise routine, XP points, streak tracking, game completion status
- **Caregiver Dashboard** — Cognitive domain scores (Memory, Attention, Executive, Strategy), trend analysis, live patient location on map, family photo management, invite link generation, doctor assignment, caregiver notes (RAG)
- **Doctor Dashboard** — Clinical view of patient cognitive trends, domain scores, game history, alert monitoring, and emailable cognitive reports

### 🆘 Emergency SOS System
- One-tap emergency alert with GPS location sharing
- Sends email notifications to both caregiver and doctor via Resend API
- Includes Google Maps link to patient's real-time location
- Resilient email resolution — checks patient document, invite records, and linked caregiver records

### 📍 Live Location Tracking
- Patients share GPS location via browser Geolocation API
- Location stored in Firebase and displayed on caregiver/doctor dashboard maps (Leaflet.js + OpenStreetMap)
- Timestamp with human-readable "time ago" display

### 🔔 Smart Alert System
- Automatically detects significant cognitive score changes
- **Critical alert** (≥15% drop) — emails caregiver recommending professional review
- **Warning alert** (≥8% drop) — emails caregiver about declining performance
- **Positive alert** (≥10% improvement) — notifies caregiver of progress

### 📸 Family Photo Management
- Caregivers upload family photos with person name and relationship
- Photos stored via Cloudinary (cloud) or local disk (fallback)
- Uploaded photos are used in the Mukh Chinibo recognition game for personalized gameplay

### 🔗 Patient-Caregiver Linking
- Caregivers create patient accounts with a 4-digit PIN and unique 6-character patient code
- Shareable invite links for easy patient onboarding
- PIN-based login designed for elderly patients (no email/password required)
- Doctor assignment by caregivers from the registered doctors list

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python 3.11+, Flask 3.0, Gunicorn |
| **Database** | Firebase Realtime Database / Firestore (REST API) |
| **AI/LLM** | Groq API (LLaMA 3.3 70B, Compound models), OpenRouter (fallback) |
| **TTS** | Edge-TTS (Microsoft Neural Voices), Google TTS (fallback) |
| **Email** | Resend API |
| **Image Storage** | Cloudinary (cloud), Local disk (fallback) |
| **Frontend** | HTML5, Tailwind CSS (CDN with Stitch design system), Vanilla JavaScript |
| **Maps** | Leaflet.js + OpenStreetMap tiles |
| **Search/RAG** | BM25 ranking with multilingual synonym expansion |
| **PWA** | Service Worker, Web App Manifest |
| **Deployment** | Render, Heroku-compatible (Procfile) |

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────┐
│                          NeuroLearn                          │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────┐   ┌──────────────┐   ┌──────────────────────┐ │
│  │ Patient   │   │  Caregiver   │   │      Doctor          │ │
│  │ (PIN/     │   │  (Email/     │   │  (Email/             │ │
│  │  Invite)  │   │   Password)  │   │   Password)          │ │
│  └─────┬─────┘   └──────┬───────┘   └──────────┬───────────┘ │
│        │                │                       │             │
│        ▼                ▼                       ▼             │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                   Flask Application                     │ │
│  │                      (app.py)                           │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │  ┌───────────┐ ┌──────────────┐ ┌────────────────────┐ │ │
│  │  │ Cognitive  │ │ AI Processor │ │   RAG Engine       │ │ │
│  │  │ Engine     │ │ (LLM Calls)  │ │  (BM25 + Notes)    │ │ │
│  │  └───────────┘ └──────────────┘ └────────────────────┘ │ │
│  │  ┌───────────┐ ┌──────────────┐ ┌────────────────────┐ │ │
│  │  │ TTS       │ │ Email        │ │   Translations     │ │ │
│  │  │ Engine    │ │ Service      │ │   (6 Languages)    │ │ │
│  │  └───────────┘ └──────────────┘ └────────────────────┘ │ │
│  │  ┌───────────┐                                         │ │
│  │  │ Storage   │                                         │ │
│  │  │ (Cloud)   │                                         │ │
│  │  └───────────┘                                         │ │
│  └─────────────────────────────────────────────────────────┘ │
│        │                │                       │             │
│        ▼                ▼                       ▼             │
│  ┌──────────┐   ┌──────────────┐   ┌──────────────────────┐ │
│  │ Firebase │   │  Groq /       │   │  Edge-TTS /          │ │
│  │ RTDB /   │   │  OpenRouter   │   │  Google TTS          │ │
│  │ Firestore│   │  (LLMs)       │   │  + Resend (Email)    │ │
│  └──────────┘   └──────────────┘   └──────────────────────┘ │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Project Structure

```
neurolearn/
├── app.py                    # Main Flask application (routes, auth, API endpoints)
├── requirements.txt          # Python dependencies
├── Procfile                  # Gunicorn process command for deployment
├── render.yaml               # Render.com deployment configuration
├── manifest.json             # PWA Web App Manifest
├── sw.js                     # Service Worker (offline caching + push notifications)
├── .env.example              # Environment variables template
├── .gitignore                # Git ignore rules
│
├── utils/                    # Backend utility modules
│   ├── ai_processor.py       # LLM integration (Groq + OpenRouter), JSON cleaning, retry logic
│   ├── cognitive_engine.py   # Game generation, scoring, adaptive difficulty, Mini-Cog, domain tracking
│   ├── email_service.py      # Email alerts via Resend API (SOS, daily reports, doctor reports)
│   ├── rag_engine.py         # RAG system — BM25 retrieval, caregiver notes indexing, synonym expansion
│   ├── storage.py            # Cloudinary image upload with local fallback
│   ├── tts_engine.py         # Text-to-Speech via Edge-TTS with Google TTS fallback
│   └── translations.py       # Complete UI translations for 6 languages (1200+ keys)
│
├── templates/                # Jinja2 HTML templates
│   ├── base.html             # Base layout with navbar, SOS button, language selector, TTS
│   ├── index.html            # Landing page
│   ├── login.html            # Email/password login (caregiver/doctor)
│   ├── login_pin.html        # PIN-based login (patient)
│   ├── signup.html           # Registration (caregiver/doctor only)
│   ├── join_invite.html      # Invite link PIN verification page
│   ├── onboarding.html       # Patient onboarding with Mini-Cog assessment
│   ├── dashboard.html        # Patient dashboard (daily routine, XP, streak)
│   ├── caregiver_dashboard.html  # Caregiver dashboard (full patient management)
│   ├── doctor_dashboard.html # Doctor dashboard (clinical cognitive view)
│   ├── game.html             # Recognition & Pattern game interface
│   ├── game_bagh.html        # Bagh-Baak strategy board game
│   ├── results.html          # Game results display
│   ├── companion.html        # AI Memory Companion chat interface
│   └── cognitive_report.html # Cognitive health report (emailable to doctor)
│
├── static/
│   ├── css/
│   │   ├── main.css          # Global application stylesheet
│   │   ├── companion.css     # AI Companion page styles
│   │   ├── game.css          # Game interface styles
│   │   ├── game_bagh.css     # Bagh-Baak board game styles
│   │   └── report.css        # Cognitive report page styles
│   ├── js/
│   │   └── main.js           # Core JavaScript (SOS, location, TTS, PWA registration)
│   ├── uploads/              # Local family photo storage (per patient)
│   └── favicon.svg           # App favicon (SVG)
│
└── data/
    └── rag/                  # Local persistent RAG note storage (JSON per patient)
```

---

## Getting Started

### Prerequisites

- **Python 3.11+**
- **pip** (Python package manager)
- A **Firebase** project (Realtime Database or Firestore)
- A **Groq** API key (free tier available)
- *(Optional)* Resend API key for email alerts
- *(Optional)* Cloudinary account for cloud photo storage

### Installation

1. **Clone the repository:**

```bash
git clone https://github.com/your-username/neurolearn.git
cd neurolearn
```

2. **Create a virtual environment:**

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

3. **Install dependencies:**

```bash
pip install -r requirements.txt
```

4. **Set up environment variables:**

```bash
cp .env.example .env
```

Edit `.env` with your API keys (see [Environment Variables](#environment-variables) below).

5. **Run the application:**

```bash
python app.py
```

The app will be available at `http://localhost:8000`.

---

## Environment Variables

Create a `.env` file in the root directory. See [`.env.example`](.env.example) for the full template.

| Variable | Required | Description |
|---|---|---|
| `FLASK_SECRET_KEY` | Yes | Flask session encryption key |
| `FIREBASE_PROJECT_ID` | Yes | Firebase project ID |
| `FIREBASE_API_KEY` | Yes* | Firebase REST API key (required for Firestore mode) |
| `FIREBASE_DATABASE_URL` | Yes* | Firebase Realtime Database URL (if using RTDB mode) |
| `GROQ_API_KEY` | Yes | Groq API key for LLM-powered companion and game content |
| `COMPANION_MODEL` | No | LLM model for AI Companion (default: `groq/compound-mini`) |
| `RESEND_API_KEY` | No | Resend API key for SOS alerts and email reports |
| `RESEND_FROM_EMAIL` | No | Sender email for notifications |
| `CLOUDINARY_CLOUD_NAME` | No | Cloudinary cloud name for photo uploads |
| `CLOUDINARY_UPLOAD_PRESET` | No | Cloudinary unsigned upload preset |
| `PORT` | No | Server port (default: `8000`) |

> **Note:** The application supports **two Firebase modes**. If `FIREBASE_DATABASE_URL` is set, it uses Firebase Realtime Database. Otherwise, it uses Firestore REST API with `FIREBASE_API_KEY`.

---

## User Roles & Authentication

NeuroLearn implements a three-role system with role-specific authentication:

### Caregiver
- Registers via email/password on the signup page
- Creates patient accounts with profile details (name, age, gender, region, language, dementia stage)
- Generates 4-digit PINs and shareable invite links for patients
- Accesses the caregiver dashboard to monitor cognitive health
- Can assign a doctor to the patient

### Doctor
- Registers via email/password on the signup page (role: doctor)
- Accesses a clinical dashboard with cognitive trends and domain analytics
- Can email cognitive health reports
- Gets assigned to patients by caregivers

### Patient
- **Cannot self-register** — must be added by a caregiver
- Logs in via **4-digit PIN** + patient code (dementia-friendly, no email/password)
- Can also log in through a caregiver-generated **invite link**
- Completes Mini-Cog assessment during onboarding
- Accesses cognitive games, AI companion, and SOS features

---

## Cognitive Games

### 1. Mukh Chinibo — Face Recognition (Domain: Memory)

A multi-mode face recognition game that uses **real family photos** uploaded by caregivers:

| Mode | Description |
|---|---|
| **Name Text** | Show a family photo, patient picks the correct name from 4 text options |
| **Relation** | Show a family photo, patient identifies the relationship |
| **Image Grid** | "Who is your [daughter]?" — patient picks the correct photo from a grid |
| **Lineup** | "Find [person name]" — patient identifies the correct person in a photo lineup |
| **Yes/No** | Show a photo with a name label, patient taps Yes or No |

When no family photos are uploaded, the game falls back to culturally-relevant content (NE Indian cultural items, foods, landmarks) in the patient's language.

### 2. Bihu Rang — Pattern Recall (Domain: Attention)

A sequential pattern memory game using **NE Indian cultural motifs**:

- **6 motifs:** Gamosa, Kopou Orchid, Elephant, Peacock, Bamboo, Fish
- Each motif has a unique SVG icon and color
- Motifs light up in a sequence → patient must replay the sequence in order
- Difficulty scales: Easy (2 items, 3s display), Medium (3 items, 2.5s), Hard (4 items, 2s)
- Progressive rounds with increasing pattern length

### 3. Bagh-Baak — Tiger Hunt (Domain: Strategy)

A traditional NE Indian strategy board game rendered entirely client-side:

- Tiger vs. Goats strategic gameplay
- Adaptive AI difficulty
- Exercises executive function and strategic planning

### Adaptive Difficulty

The system automatically adjusts game difficulty based on the average accuracy of the patient's last 3 games:

| Average Accuracy | Next Difficulty |
|---|---|
| ≥ 85% | Hard |
| ≥ 60% | Medium |
| < 60% | Easy |

### Scoring

| Accuracy | XP Earned | Grade |
|---|---|---|
| ≥ 90% | 300 XP | Excellent! 🌟 |
| ≥ 70% | 200 XP | Great job! 👏 |
| ≥ 50% | 150 XP | Good effort! 💪 |
| < 50% | 100 XP | Keep practicing! 🌱 |

---

## AI Memory Companion

The AI Memory Companion is a conversational chatbot implementing **reminiscence therapy** — a clinically recognized approach for dementia care. It runs on the `/companion` route.

### How It Works

1. Patient sends a message in their preferred language
2. The system retrieves relevant **caregiver notes** via the RAG engine (medications, family details, routines, item locations)
3. A detailed system prompt is built including patient profile (name, age, region, dementia stage), RAG context, and conversation history
4. The LLM generates a warm, culturally-aware response entirely in the patient's language
5. Conversation is logged to Firebase for caregiver review

### Key Behaviors

- Responds **only** in the patient's preferred language (strict language rule)
- **Never** says "you already told me that" — always responds as if hearing it for the first time
- References cultural elements from the patient's region (Bihu, Diwali, Holi, local foods, landmarks)
- Keeps responses to 2–3 sentences with a gentle follow-up question
- Uses warm emoji sparingly (🌸, 😊, 🎵, ☀️)

### LLM Routing

The AI processor (`utils/ai_processor.py`) implements intelligent routing with fallbacks:

- **Primary:** Groq API (free, fast inference for LLaMA 3.3 70B, Compound models)
- **Fallback:** OpenRouter API (supports hundreds of models)
- **Retry logic:** Exponential backoff with up to 5 retries
- **Rate limit handling:** Automatic model rotation between `groq/compound-mini` and `groq/compound` on 429 errors
- **JSON response cleaning:** Deep cleaning of AI responses for reliable JSON parsing

---

## RAG Engine

The RAG (Retrieval-Augmented Generation) engine (`utils/rag_engine.py`) provides **personalized context retrieval** for the AI companion. It uses a lightweight, zero-dependency BM25 search implementation.

### Data Categories Indexed

| Category | Description | Example |
|---|---|---|
| Medication | Medicine schedules and reminders | "Donepezil 5mg after breakfast" |
| Item Location | Where patient's belongings are kept | "Glasses are on the bedside table" |
| Family | Family member names and relationships | "Son Rahul lives in Guwahati" |
| Daily Routine | Morning/afternoon/bedtime habits | "Morning tea on the balcony at 7 AM" |
| Memory Anchor | Things the patient frequently forgets | "The front door is always locked" |
| Doctor Prescription | Clinical or prescription notes | "Dr. Baruah's clinic appointment on Tuesdays" |

### Multilingual Synonym Expansion

The BM25 search includes a comprehensive synonym map covering:
- **English ↔ Hindi ↔ Marathi ↔ Assamese ↔ Bengali ↔ Manipuri** translations
- Common transliterations (e.g., "chashma" → "glasses" → "चश्मा" → "চছমা")
- Family relation terms, medical terms, location words, and routine vocabulary

### Storage

- **Primary:** Firebase (`caregiver_notes` collection)
- **Local backup:** JSON files in `data/rag/` (per patient ID)

---

## Cognitive Scoring & Alerts

### Cognitive Domains Tracked

| Domain | Game Source |
|---|---|
| **Memory** | Mukh Chinibo (Face Recognition) |
| **Attention** | Bihu Rang (Pattern Recall) |
| **Executive** | Complex task performance |
| **Strategy** | Bagh-Baak (Tiger Hunt) |

### Scoring Methodology

- Domain scores are calculated from the **last 10 games** per domain
- **Trend calculation:** Compares average accuracy of first-half vs. second-half of recent games
- **Overall cognitive score:** Weighted average across all active domains

### Alert Thresholds

| Score Change | Alert Type | Action |
|---|---|---|
| ≤ -15% drop | 🚨 Critical | Email caregiver — recommend professional review |
| ≤ -8% drop | ⚠️ Warning | Email caregiver — notify declining performance |
| ≥ +10% improvement | ✅ Positive | Notify caregiver of progress |

### Cognitive Reports

The `/report` route generates a comprehensive cognitive health report that can be **emailed directly to the assigned doctor** via the Resend API. Reports include domain scores, trends, overall cognitive score, and patient location.

---

## Multilingual Support

NeuroLearn provides complete UI localization and content generation in **6 languages**:

| Code | Language | Script |
|---|---|---|
| `en` | English | Latin |
| `hi` | Hindi | Devanagari (हिंदी) |
| `mr` | Marathi | Devanagari (मराठी) |
| `as` | Assamese | Bengali script (অসমীয়া) |
| `bn` | Bengali | Bengali script (বাংলা) |
| `mni` | Manipuri (Meitei) | Bengali script (মৈতৈলোন্) |

### What's Localized

- ✅ Complete UI translations (1200+ translation keys in `utils/translations.py`)
- ✅ Game titles, instructions, and content (all 3 games)
- ✅ Mini-Cog assessment words (culturally resonant per language)
- ✅ Daily routine labels and descriptions
- ✅ AI Companion responses (strict single-language rule)
- ✅ RAG synonym maps (cross-language retrieval)
- ✅ TTS voice selection per language
- ✅ SOS and navigation labels

### Language Selection

- Language is synchronized via a `@app.before_request` hook before each page load
- Can be set via the navbar language selector, URL parameter (`?lang=hi`), session, patient profile, or cookie
- For patients, the language is automatically set from their profile (assigned by the caregiver)
- Injected into all templates via Flask context processor

---

## Text-to-Speech (TTS)

The TTS engine (`utils/tts_engine.py`) provides **multilingual speech synthesis** via the `/api/tts/speak` endpoint.

### Voice Technology

| Priority | Engine | Features |
|---|---|---|
| **Primary** | Microsoft Edge-TTS | Neural voices, natural prosody, adjustable rate/pitch |
| **Fallback** | Google Translate TTS | Broader language coverage, splits text into 180-char chunks |

### Language-Voice Mapping

| Language | Female Voice | Male Voice |
|---|---|---|
| Hindi | `hi-IN-SwaraNeural` | `hi-IN-MadhurNeural` |
| Marathi | `mr-IN-AarohiNeural` | `mr-IN-ManoharNeural` |
| Assamese | `bn-BD-NabanitaNeural` | `bn-BD-PradeepNeural` |
| Bengali | `bn-BD-NabanitaNeural` | `bn-BD-PradeepNeural` |
| Manipuri | `bn-BD-NabanitaNeural` | `bn-BD-PradeepNeural` |
| English | `en-US-AriaNeural` | `en-US-ChristopherNeural` |

> **Note:** Assamese and Manipuri use Bengali neural voices as they share Eastern Indic phonetic patterns, ensuring natural-sounding output.

Audio is **streamed in real-time** as `audio/mpeg` chunks — no files are saved to disk.

---

## Email Notifications

The email service (`utils/email_service.py`) uses the **Resend API** to send styled HTML emails:

| Email Type | Trigger | Recipients |
|---|---|---|
| **SOS Emergency Alert** | Patient taps SOS button | Caregiver + Doctor |
| **Daily Brain Report** | Scheduled / manual | Caregiver |
| **Smart Alert** | Cognitive score change > threshold | Caregiver |
| **Cognitive Health Report** | Caregiver sends from `/report` | Doctor |

All emails feature responsive HTML design with color-coded headers (red for SOS, green for daily reports, yellow for warnings, purple for doctor reports).

---

## Progressive Web App (PWA)

NeuroLearn is installable as a PWA on mobile and desktop devices:

- **Web App Manifest** (`manifest.json`) — standalone display, portrait orientation, health/medical/games categories
- **Service Worker** (`sw.js`) — caches essential assets for offline access, network-first strategy with cache fallback
- **Push Notifications** — infrastructure for FCM push notifications with vibration patterns and action buttons
- **Offline Support** — cached HTML shell served when network is unavailable

---

## Deployment

### Render (Recommended)

The project includes a [`render.yaml`](render.yaml) for one-click deployment to Render:

```bash
# Render automatically uses:
# Build: pip install -r requirements.txt
# Start: gunicorn app:app --workers 2 --threads 4 --timeout 120
```

Set your environment variables in the Render dashboard.

### Heroku

```bash
# Uses the Procfile:
web: gunicorn app:app --workers 2 --threads 4 --timeout 120
```

### Local Development

```bash
python app.py
# Runs on http://localhost:8000 with debug mode enabled
```

---

## API Endpoints

### Authentication
| Method | Endpoint | Description |
|---|---|---|
| `GET/POST` | `/signup` | Caregiver/Doctor registration |
| `GET/POST` | `/login` | Email/password login |
| `GET/POST` | `/login-pin` | Patient PIN-based login |
| `GET/POST` | `/join/<token>` | Invite link login |
| `GET` | `/logout` | Logout |
| `GET/POST` | `/set-language` | Set preferred language (via query param or form) |

### Patient Management
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/add-patient` | Caregiver creates patient account |
| `POST` | `/api/generate-invite` | Generate new invite link |
| `POST` | `/api/link-patient` | Link caregiver/doctor to patient by code |
| `GET` | `/api/patient-pin` | Get patient's PIN and code |

### Cognitive Games
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/game/<game_type>` | Load game page (recognition, pattern, bagh-baak) |
| `GET` | `/api/game-data/<game_type>` | Generate game content via cognitive engine |
| `POST` | `/api/game-complete` | Submit game results and trigger alerts |
| `GET` | `/results` | View last game result |

### AI Companion
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/companion` | Companion chat page |
| `POST` | `/api/companion-chat` | Send message to AI companion |

### Caregiver Notes (RAG)
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/caregiver-notes` | Get indexed notes and raw notes |
| `POST` | `/api/caregiver-notes` | Save and index caregiver notes |

### Photos & Doctor
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/upload-family-photo` | Upload family photo |
| `POST` | `/api/delete-family-photo` | Delete family photo |
| `GET` | `/api/family-photos` | Get all family photos |
| `GET` | `/api/doctors` | List registered doctors |
| `POST` | `/api/assign-doctor` | Assign doctor to patient |

### Location & SOS
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/sos-alert` | Trigger SOS alert with location |
| `POST` | `/api/share-location` | Share patient's GPS location |
| `GET` | `/api/patient-live-location` | Get patient's last known location |

### Reports & Analytics
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/report` | Cognitive health report page |
| `POST` | `/api/email-report` | Email report to doctor |
| `GET` | `/api/cognitive-trends` | Get cognitive trend data for charts |
| `GET` | `/api/daily-routine` | Get localized daily exercise routine |

### TTS & PWA
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/tts/speak` | Stream TTS audio |
| `GET` | `/manifest.json` | PWA manifest |
| `GET` | `/sw.js` | Service worker |
| `POST` | `/api/save-push-token` | Save FCM push notification token |

---

## Database Schema

The application uses Firebase (RTDB or Firestore) with these collections:

| Collection | Purpose | Key Fields |
|---|---|---|
| `users` | All user accounts | `name`, `email`, `role`, `pin`, `patient_code`, `patient_profile_json`, `linked_patient_id`, `linked_caregiver_id` |
| `game_results` | Game performance records | `user_id`, `game_type`, `accuracy`, `xp`, `domain`, `date`, `timestamp` |
| `companion_logs` | AI companion conversations | `user_id`, `patient_message`, `ai_response`, `language`, `timestamp` |
| `family_photos` | Uploaded family photos | `patient_id`, `person_name`, `relationship`, `photo_url`, `uploaded_at` |
| `locations` | Patient GPS locations | `latitude`, `longitude`, `url`, `timestamp` |
| `invites` | Patient invite links | `token`, `caregiver_id`, `patient_id`, `pin`, `used` |
| `caregiver_notes` | RAG note storage | `patient_id`, `raw_notes`, `chunks` |
| `sos_logs` | SOS event records | `user_id`, `patient_name`, `location_url`, `timestamp` |
| `push_tokens` | FCM push tokens | `token`, `updated_at` |

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

```
Copyright (c) 2026 Syntax Syndicate
```

---

## Team

**Team Syntax Syndicate**

Built for **Smart India Hackathon 2026** — Problem Statement SIH26003 under the **Ministry of Development of North Eastern Region (MDoNER)**.

---

<div align="center">

**Made with ❤️ for the elderly of North-East India**

🧠 *NeuroLearn — Because every memory matters.*

</div>