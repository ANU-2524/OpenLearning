# OpenLearning AI

> **Learn anything. Follow a structured path. Without expensive courses.**

OpenLearning AI is an intelligent learning platform that transforms any topic or paid course into a structured, interactive curriculum powered by high-quality free resources and AI.

![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

## Overview

The internet is full of learning resources, but finding the right content and turning it into a structured learning journey is still a challenge.

OpenLearning AI bridges this gap through an **Intelligent Aggregation Layer**. Give it a topic or a link to a paid bootcamp, and it generates a structured syllabus, maps relevant free YouTube videos to each module, and creates an interactive learning environment around them.

From understanding concepts with a context-aware AI tutor to testing knowledge through quizzes and planning study sessions, OpenLearning AI brings the entire learning journey together in one place.

## Key Features

- **AI-Powered Curriculum Generation**  
  Turn any topic into a structured, personalized learning roadmap with clear modules and learning objectives.

- **Paid Course to Free Learning**  
  Extract the syllabus from a paid course and recreate its learning structure using relevant free video resources.

- **Context-Aware AI Tutor**  
  Ask questions while watching a video. The tutor uses its transcript as context to provide relevant, grounded explanations.

- **Real-Time Voice Mentorship**  
  Interact with the AI tutor through natural, hands-free voice conversations powered by Gemini Live.

- **Automated Knowledge Assessment**  
  Generate quizzes for each learning module to evaluate understanding before moving forward.

- **Personalized Study Scheduling**  
  Convert your learning roadmap into a weekly study schedule based on your availability.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite, TypeScript, TailwindCSS, Framer Motion, Spline |
| Node.js Backend | Node.js, Express, WebSockets, Supabase |
| AI Engine | Python, FastAPI, Crawl4AI, Gemini 2.5 Flash, Pydantic |
| Database & Authentication | Supabase, PostgreSQL, Supabase Auth |

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js v18 or later
- Python 3.10 or later
- A Supabase account
- A Google Gemini API key

### 1. Frontend Setup

Navigate to the frontend directory and install dependencies:

```bash
cd frontend
npm install
npm run dev
```

### 2. Node.js Backend Setup

Open a new terminal and navigate to the backend directory:

```bash
cd backend
npm install
node server.js
```

### 3. Python AI Engine Setup

Open another terminal and navigate to the Python engine directory:

```bash
cd engine
pip install -r requirements.txt
python main.py
```

### Environment Configuration

Configure the required environment variables in the appropriate `.env` files before starting the services.

You will need credentials for Supabase and Google Gemini. Never commit API keys, database credentials, or other secrets to version control.

## Project Documentation

For a deeper understanding of the system architecture, product vision, AI workflows, and technical implementation, refer to:

[PROJECT_DOCUMENTATION.md](./memory-bank/final_docs/PROJECT_DOCUMENTATION.md)

## Contributing

OpenLearning AI was built by **Team Aarambh** for the **AWS AI for Bharat Hackathon**.

Contributions, ideas, and improvements are welcome. Feel free to explore the project, report issues, or submit pull requests.

## License

This project is licensed under the [MIT License](LICENSE).
