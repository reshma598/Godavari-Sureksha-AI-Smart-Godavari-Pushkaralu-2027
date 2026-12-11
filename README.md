# Godavari-Sureksha-AI-Smart-Godavari-Pushkaralu-2027
AI-powered crowd monitoring, smart ghat navigation, facility discovery, emergency management and multi-agent automation platform for Godavari Pushkaralu 2027.
# 🛡️ Godavari Sureksha AI – Smart Godavari Pushkaralu 2027

### Every Pilgrim Matters. Every Second Counts.

An AI-powered smart festival management and public safety platform designed to improve pilgrim safety, crowd management, emergency coordination and facility accessibility during **Godavari Pushkaralu 2027**.

The project combines Artificial Intelligence, Machine Learning, Computer Vision, intelligent automation and location-based services to support pilgrims, volunteers and festival administrators through one unified application.

---

## 🎯 Project Objective

To develop an intelligent festival management system that monitors crowd conditions, predicts overcrowding, assists pilgrims in finding nearby facilities and automates important operational workflows.

The platform aims to reduce manual intervention, improve emergency response coordination and provide better access to essential services.

## 🚀 Key Features

### 1. AI-Powered Crowd Monitoring
- Crowd monitoring and population estimation.
- People detection and tracking.
- Ghat-wise crowd analysis.
- Crowd density classification.
- Visual crowd monitoring dashboard.

### 2. Intelligent Crowd Prediction
- Machine Learning-based crowd forecasting.
- 30-minute and 60-minute crowd predictions.
- Peak-hour identification.
- Less-crowded ghat recommendations.

### 3. Smart Ghat Management
- Ghat information and location management.
- Crowd population and capacity monitoring.
- Ghat availability and operational status.
- Alternative ghat recommendations.

### 4. Interactive Map & Facility Finder
- Interactive OpenStreetMap integration.
- Ghat-wise geographical locations.
- Medical centres and first-aid facilities.
- Drinking water facilities.
- Public toilets.
- Parking areas and shuttle stops.
- Hazard and restricted-area locations.
- Location markers with facility information and directions.

### 5. AI Pilgrim Assistant
- Gemini-powered conversational assistance.
- Multilingual support.
- Location-based facility discovery.
- Answers to festival-related queries.
- Voice-based assistance where supported.

### 6. AI & Automation Engine
- Multi-agent AI collaboration.
- Automated incident classification and prioritisation.
- Crowd-risk alert generation.
- Intelligent volunteer allocation recommendations.
- Automated escalation workflows.
- Complaint tracking and resolution monitoring.
- AI Agent Activity Center for workflow visibility.

### 7. Emergency Management
- Emergency incident reporting.
- Incident prioritisation.
- Emergency alert management.
- Missing-person assistance.
- Volunteer coordination.

### 8. Unified Festival Control Dashboard
- Festival-wide operational overview.
- Incident statistics.
- Crowd alerts.
- Volunteer activity.
- Pending and resolved tasks.
- Performance analytics.

---

## 🧠 AI & Automation Workflow

The application follows an intelligent workflow:

```text
        PILGRIM / VOLUNTEER / ADMIN
                    |
              WEB APPLICATION
                    |
             FASTAPI BACKEND
                    |
          AI AUTOMATION ENGINE
                    |
       ---------------------------
       |            |            |
   Crowd AI     Incident AI   Gemini AI
       |            |            |
   Prediction   Classification  Assistance
       |            |            |
       ---------------------------
                    |
           WORKFLOW AUTOMATION
                    |
       ---------------------------
       |            |            |
     Alerts     Volunteer     Ghat
                Allocation   Suggestions
                    |
           AGENT ACTIVITY CENTER
                    |
               DATABASE
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript, CSS |
| Backend | Python, FastAPI |
| Database | SQLite |
| Generative AI | Google Gemini API |
| Machine Learning | Scikit-learn, Random Forest |
| Computer Vision | YOLO, OpenCV |
| Object Tracking | ByteTrack |
| Data Processing | Pandas, NumPy |
| Mapping | OpenStreetMap, Leaflet |
| Development Tools | VS Code, Git, GitHub |

*Technology status may vary by module; only mark an integration as completed after testing it.*

## 🏗️ Application Architecture

```text
godavari-sureksha-ai/
│
├── backend/
│   ├── app/
│   │   ├── agents/
│   │   ├── routers/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── workers/
│   │   ├── config.py
│   │   ├── database.py
│   │   └── main.py
│   │
│   ├── tests/
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── pages/
│   │   └── ...
│   └── package.json
│
├── docs/
├── .gitignore
└── README.md
```

*The structure above is representative. Refer to the actual repository for the complete directory structure.*

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10 or later
- Node.js and npm
- Git
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd godavari-sureksha-ai
```

### 2. Backend Setup

```bash
cd backend
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
GEMINI_API_KEY=your_gemini_api_key
LLM_PROVIDER=gemini
LLM_MODEL=gemini-2.5-flash
```

Never upload your actual API key to GitHub.

### 4. Start Backend

```bash
uvicorn app.main:app --reload --port 8000
```

Backend:

```text
http://localhost:8000
```

API documentation:

```text
http://localhost:8000/docs
```

### 5. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend:

```text
http://localhost:5173
```

*Use the actual startup command and port configured in your project if they differ from these examples.*

---

## 🌍 Expected Impact

- Improves pilgrim access to essential facilities.
- Supports safer crowd distribution across ghats.
- Helps administrators identify potential crowd risks.
- Improves incident tracking and coordination.
- Reduces repetitive manual operational tasks.
- Supports better festival-wide decision-making.

## 🔮 Future Enhancements

- Integration with verified government camera feeds.
- Real-time crowd analytics across multiple ghats.
- Advanced predictive risk modelling.
- Multilingual voice-based assistance.
- Verified live parking and shuttle availability.
- Expanded multi-agent automation.
- Integration with authorised emergency response systems.

## 🏆 Hackathon Theme

**Domain: Artificial Intelligence & Automations**

This project demonstrates how AI, Machine Learning, Computer Vision and workflow automation can be combined to create a smarter, safer and more accessible festival management ecosystem.

---

## 👩‍💻 Developed By

**Team SRM**
PATAMSETTI RESHMA

**Project:** Godavari Sureksha AI – Smart Godavari Pushkaralu 2027

**Tagline:** Every Pilgrim Matters. Every Second Counts.
