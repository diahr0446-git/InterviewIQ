# InterviewIQ AI – Voice-Based Mock Interview Platform

**An AI-powered mock interview and evaluation platform for engineering students.**

InterviewIQ is a 5th-semester mini project designed to help engineering students practise technical interviews, improve their communication, and evaluate their technical knowledge through AI-powered feedback.

🌐 **Live Demo:** https://diadisha.pythonanywhere.com

💻 **GitHub Repository:** https://github.com/diahr0446-git/InterviewIQ

---

## Overview

InterviewIQ simulates a technical interview using voice interaction and AI-based answer evaluation.

The platform presents interview questions, allows students to respond, processes their answers, and provides feedback to help them understand their performance.

The system includes student authentication, interview management, voice processing, answer evaluation, performance reports, interview history, and progress tracking.

## Key Features

- **Student Authentication:** User registration and login.
- **Mock Interviews:** Practise technical interview questions.
- **Voice Interaction:** Interact with the interview system using voice.
- **Speech Transcription:** Convert spoken answers into text.
- **AI-Based Evaluation:** Evaluate answers using the Groq API.
- **Performance Feedback:** Receive feedback on interview answers.
- **Reports:** View interview performance reports.
- **Interview History:** Review previous interview attempts.
- **Progress Tracking:** Monitor performance through visual progress graphs.
- **Question Bank:** Access subject-based technical interview questions.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| Database | SQLite |
| AI Integration | Groq API |
| Voice Processing | Speech processing and transcription |
| Charts | Chart.js |
| Deployment | PythonAnywhere |
| Version Control | Git and GitHub |

## How It Works

1. The student registers or logs in.
2. The student starts a mock interview.
3. The system presents a technical interview question.
4. The student responds using voice.
5. The spoken response is converted into text.
6. The answer is evaluated using AI.
7. The student receives feedback and a performance report.
8. Previous interview results can be reviewed to track improvement.

## AI-Based Answer Evaluation

The AI evaluation component analyses student answers based on predefined evaluation criteria.

The evaluation considers:

- Relevance of the answer
- Technical correctness
- Completeness
- Important technical concepts
- Clarity of explanation

The Groq API is used for AI-powered processing and evaluation.

## System Architecture

The application follows a Flask-based architecture:

**Frontend → Flask Backend → Database and AI Processing → Evaluation and Reports**

- The frontend provides the user interface.
- Flask handles application routes and interview operations.
- SQLite stores application data.
- The AI integration processes and evaluates student answers.
- Reports and progress visualisations present the results.

## Project Structure

```text
InterviewIQ/
│
├── run.py
├── requirements.txt
├── README.md
├── .env.example
├── .gitignore
├── add_new_subjects.py
├── new_subject_questions.json
│
└── interviewiq/
    ├── __init__.py
    ├── auth.py
    ├── db.py
    ├── engine.py
    ├── evaluator.py
    ├── interview.py
    ├── reports.py
    ├── transcribe.py
    ├── schema.sql
    │
    ├── data/
    │   ├── questions.json
    │   └── learning_answers.json
    │
    ├── static/
    │   ├── css/
    │   └── js/
    │
    └── templates/
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/diahr0446-git/InterviewIQ.git
cd InterviewIQ
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**macOS / Linux**

```bash
source .venv/bin/activate
```

**Windows**

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the API key

Create a `.env` file using the example configuration:

```bash
cp .env.example .env
```

For Windows:

```bash
copy .env.example .env
```

Add your Groq API key to the `.env` file:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Keep your actual API key private. Never upload your `.env` file to GitHub.

### 5. Run the application

```bash
python run.py
```

Open the application in your browser:

http://127.0.0.1:5000

Allow microphone access when prompted. Chrome or Edge is recommended for browser-based voice features.

## Deployment

InterviewIQ is deployed using PythonAnywhere.

**Live Application:** https://diadisha.pythonanywhere.com

## Known Limitations

- Speech recognition accuracy may vary depending on microphone quality, background noise, and accent.
- AI-generated evaluations are intended as guidance and may differ from human examiner assessments.
- The project uses a limited technical question bank.
- SQLite is suitable for a prototype but may need to be replaced for larger-scale deployments.
- Advanced features such as resume analysis, adaptive follow-up questions, and institution-level analytics can be considered for future development.

## Future Enhancements

- Resume-based interview questions.
- Adaptive follow-up questions.
- Expanded technical question bank.
- Improved speech recognition using dedicated speech-to-text models.
- Advanced performance analytics.
- Multi-institution support.

## Project Information

**Project Name:** InterviewIQ AI  
**Project Type:** 5th-Semester Mini Project  
**Domain:** Artificial Intelligence and Web Application Development  
**Purpose:** AI-powered technical interview practice and performance evaluation.

---

*InterviewIQ – Practise. Improve. Succeed.*
