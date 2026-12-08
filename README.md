# Speech Analysis Web Application

A full-stack web application designed to help users improve their spoken English through automated speech analysis. Users can record or upload audio and receive insights into grammar, vocabulary richness, filler words, speaking speed (WPM), and sentiment.

The application combines speech recognition and Natural Language Processing (NLP) to generate a weighted communication score and track speaking performance through a personalized dashboard.

## Features

- **User Authentication:** User registration, login, logout, and JWT-based protected routes.
- **Audio Recording:** Record speech directly through the browser using the MediaRecorder API, with a live waveform meter.
- **Speech-to-Text:** Convert recorded audio into text using Faster-Whisper.
- **Grammar Analysis:** Identify grammatical errors using LanguageTool.
- **Vocabulary Analysis:** Evaluate lexical diversity and advanced-word usage using spaCy.
- **Filler Word Detection:** Identify commonly used filler words such as "um", "uh", "like", and "you know".
- **Speaking Speed Analysis:** Calculate speaking speed in words per minute (WPM).
- **Sentiment Analysis:** Analyze the emotional tone of speech using NLTK VADER.
- **Communication Score:** Generate an overall score based on five speech analysis metrics.
- **Performance Dashboard:** Display average score, best score, average WPM, filler statistics, and score trends.
- **Report Management:** Save, view, and delete previous speech analysis reports.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, JavaScript, React Router, Axios |
| UI and Visualization | HTML, CSS, Chart.js, react-chartjs-2 |
| Backend | Python, FastAPI |
| Database | SQLite, SQLAlchemy |
| Authentication | JWT, Passlib, bcrypt |
| Speech Recognition | Faster-Whisper |
| NLP | spaCy, NLTK VADER, LanguageTool |
| Data Processing | Pandas, NumPy |
| Development Tools | VS Code, Postman, Git, GitHub |

## System Architecture

```text
          User
           |
           v
    React Frontend
           |
           | REST API Requests
           v
      FastAPI Backend
           |
     +-----+------+
     |            |
     v            v
Authentication  Audio Processing
     |            |
     |            v
     |       Faster-Whisper
     |            |
     |            v
     |       Speech Transcript
     |            |
     |            v
     |       NLP Analysis
     |            |
     |     +------+------+
     |     |      |      |
     |   Grammar Vocabulary
     |   Fillers  WPM  Sentiment
     |            |
     +------------+
           |
           v
    Score Calculation
           |
           v
      SQLite Database
           |
           v
    Reports and Dashboard
```

## Speech Analysis and Scoring

The application evaluates speech using five metrics. Each metric receives a score from 0 to 100.

| Metric | Weight | Description |
|---|---:|---|
| Grammar | 30% | Evaluates grammatical accuracy |
| Vocabulary | 25% | Measures lexical diversity and advanced-word usage |
| Speaking Speed (WPM) | 20% | Evaluates speaking speed against the target range |
| Filler Words | 15% | Measures the frequency of filler words |
| Sentiment | 10% | Evaluates sentiment using VADER |

### Overall Communication Score

The overall score is calculated using a weighted scoring approach:

```text
Overall Score =
    (Grammar Score × 0.30) +
    (Vocabulary Score × 0.25) +
    (WPM Score × 0.20) +
    (Filler Score × 0.15) +
    (Sentiment Score × 0.10)
```

The final score ranges from 0 to 100.

## Project Structure

```text
Speech-Analysis-Web-App/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   ├── auth.py
│   │   │
│   │   ├── routers/
│   │   │   ├── auth_routes.py
│   │   │   ├── speech_routes.py
│   │   │   └── report_routes.py
│   │   │
│   │   └── services/
│   │       ├── transcription.py
│   │       ├── analysis.py
│   │       └── scoring.py
│   │
│   ├── data/
│   ├── uploads/
│   ├── requirements.txt
│   ├── .env.example
│   └── run.py
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── components/
│   │   ├── pages/
│   │   └── styles/
│   │
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── .env.example
│
└── README.md
```

## Prerequisites

Install the following before running the application:

- Python 3.10 or later
- Node.js 18 or later
- npm
- Java 8 or later (for LanguageTool)
- Git
- FFmpeg, if required by your audio-decoding environment

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Speech-Analysis-Web-App.git

cd Speech-Analysis-Web-App
```

Replace `YOUR_USERNAME` with your GitHub username.

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Download the required NLP resources:

```bash
python -m spacy download en_core_web_sm
```

```bash
python -m nltk.downloader vader_lexicon punkt punkt_tab
```

Configure environment variables:

```bash
copy .env.example .env
```

For macOS/Linux:

```bash
cp .env.example .env
```

Update the environment variables as required, especially the JWT secret key.

Start the backend server:

```bash
python run.py
```

Backend API:

```text
http://localhost:8000
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Configure environment variables:

```bash
copy .env.example .env
```

For macOS/Linux:

```bash
cp .env.example .env
```

Start the development server:

```bash
npm run dev
```

Frontend application:

```text
http://localhost:5173
```

## API Endpoints

All API endpoints use the `/api` prefix.

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| POST | `/api/auth/register` | No | Register a new user |
| POST | `/api/auth/login` | No | Authenticate a user |
| GET | `/api/auth/me` | Yes | Retrieve current user details |
| POST | `/api/speech/transcribe` | Yes | Upload audio and perform speech analysis |
| POST | `/api/reports` | Yes | Save an analysis report |
| GET | `/api/reports` | Yes | Retrieve saved reports |
| GET | `/api/reports/{id}` | Yes | Retrieve a specific report |
| DELETE | `/api/reports/{id}` | Yes | Delete a report |
| GET | `/api/reports/stats/dashboard` | Yes | Retrieve dashboard statistics |

Protected endpoints require a valid JWT access token in the Authorization header:

```text
Authorization: Bearer <access_token>
```

## Database Design

The application uses SQLite with SQLAlchemy ORM.

The primary database tables are:

**Users**
- Stores user account information.
- Stores securely hashed passwords.
- Supports authentication and user-specific data access.

**Reports**
- Stores speech analysis results.
- Maintains individual metric scores and overall communication scores.
- Supports report history and dashboard statistics.

The database and tables are initialized automatically during application startup, according to the backend configuration.

## Security

- Passwords are hashed using bcrypt.
- JWT tokens are used for authentication.
- Protected endpoints require user authentication.
- Reports are scoped to the authenticated user.
- Environment variables are used for sensitive configuration.
- Secret keys should never be committed to a public repository.

Ensure `.env` files, database files, virtual environments, and temporary uploads are excluded from Git where appropriate.

## Future Enhancements

- Support for multiple languages.
- More advanced pronunciation and fluency analysis.
- Personalized speech improvement recommendations.
- Progress comparison across multiple sessions.
- Enhanced visualization and performance analytics.

## Learning Outcomes

Through this project, I gained practical experience in:

- Building full-stack web applications.
- Developing REST APIs using FastAPI.
- Integrating speech recognition and NLP libraries.
- Implementing JWT authentication.
- Managing relational databases using SQLAlchemy ORM.
- Processing audio and extracting meaningful insights.
- Building interactive dashboards using React and Chart.js.

---

**Project:** Speech Analysis Web Application

**Domain:** Artificial Intelligence, Natural Language Processing, Full-Stack Development

**Developed using:** Python, FastAPI, React, and NLP technologies.
