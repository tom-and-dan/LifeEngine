# LifeEngine (University Project)

LifeEngine is a full-stack intelligent scheduling and calendar application developed collaboratively by Thomas Eardley and Daniel Dixon as their final-year Computer Science project at the University of Kent, achieving a mark of 72%.

The application combines a React frontend, Python Flask backend and PostgreSQL database to provide an intelligent calendar system that adapts to users' schedules, preferences and energy levels.

The system has a genetic scheduling optimiser, which uses energy prediction, fatigue and recovery modelling, and evolutionary optimisation techniques to generate scheduling proposals intended to improve productivity and reduce burnout.

Alongside the scheduling system, LifeEngine incorporates an AI-powered calendar agent using a locally hosted Qwen2.5 7B language model through Ollama. The agent interprets natural-language requests and translates them into calendar operations, including timezone-aware event creation.

The project also includes secure user authentication, event and preference management, responsive interfaces, and a modular backend architecture. Together, these components demonstrate the integration of full-stack development, algorithmic optimisation and applied AI within a single software project.


<img width="288" height="139.8" alt="image" src="https://github.com/user-attachments/assets/ecac1546-3b6a-4245-84f8-b6d4531bb0b4" />
<img width="287.8" height="137.4" alt="image" src="https://github.com/user-attachments/assets/de817de5-ac27-433a-9fc5-603853d5f56a" />


## Features

- Manage events and schedules through a web dashboard
- View upcoming events and calendar-based planning views
- Generate scheduling proposals using energy prediction, evaluation and a genetic algorithm
- Create calendar events through natural-language requests using a locally hosted AI agent
- Store user preferences and event settings
- Support for authentication and user-specific data

### Implementation Notes

The genetic scheduling optimiser was developed as part of the project, including energy prediction, fatigue and recovery modelling, and evolutionary scheduling techniques.

The optimiser was not fully integrated into the web application within the university project timeframe. The repository includes the implemented scheduling components alongside the full-stack calendar application and AI agent.

## Project Overview

LifeEngine is split into two main parts:

- **Frontend**: React + Vite application for the user interface
- **Backend**: Flask API that handles authentication, scheduling logic, and data persistence

## Tech Stack

### Frontend
- React
- Vite
- Chakra UI
- React Router
- Axios

### Backend
- Flask
- SQLAlchemy
- Flask-Migrate
- Flask-JWT-Extended
- PostgreSQL
- Ollama
- Qwen2.5 7B
- Python dateparser

## Repository Structure

```text
.
├── frontend/          # React application
├── web-server/        # Flask backend and API
├── 1.Docs/            # Documentation and project notes
└── README.md          # Project overview
```

## Getting Started

### Prerequisites

- Node.js and npm
- Python 3.10+
- PostgreSQL database
- A `.env` file for backend configuration

### 1. Backend Setup

```bash
cd web-server
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cp example-env.txt .env
```

Update the values in `.env` for your local database and secret keys.

Run the server:

```bash
python app.py
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The frontend will typically run on:

- http://localhost:5173

The backend API is usually available on:

- http://localhost:5000

## Environment Variables

The backend expects configuration values such as:

- `FLASK_SECRET_KEY`
- `JWT_SECRET_KEY`
- `DB_USER`
- `DB_PASS`
- `DB_HOST`
- `DB_PORT`
- `DB_NAME`

A sample configuration is provided in [web-server/example-env.txt](web-server/example-env.txt).


## Documentation

- [Technical Report](1.Docs/LifeEngine%20Technical%20Report.pdf) — System architecture, implementation decisions, technologies and project evaluation.
- [Test Plan](1.Docs/LifeEngine%20Test%20Plan.pdf) — Testing strategy, 20 system requirements, 30 test cases and requirements traceability.

These documents were produced as part of our University of Kent final-year project.


## Authors

- Thomas Eardley
- Daniel Dixon

Developed collaboratively as a final-year Computer Science project at the University of Kent.

## Project Status

University of Kent final-year Computer Science project, completed in 2026. The repository represents the academic project implementation and may receive further improvements.
