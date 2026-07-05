<div align="center">
  
  <h1>⚕️ MediCare AI</h1>
  <p><strong>Personalized Healthcare & Medicine Recommendation System</strong></p>
  <p><em>An intelligent triage tool providing fast, evidence-informed preliminary assessments to support clinical decision-making.</em></p>

  <!-- Badges -->
  <p>
    <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge" alt="License"></a>
    <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.11-3776AB.svg?style=for-the-badge&logo=python&logoColor=white" alt="Python"></a>
    <a href="https://flask.palletsprojects.com/"><img src="https://img.shields.io/badge/Flask-3.1.3-000000.svg?style=for-the-badge&logo=flask&logoColor=white" alt="Flask"></a>
    <a href="https://scikit-learn.org/"><img src="https://img.shields.io/badge/scikit--learn-1.8.0-F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn"></a>
    <br>
    <a href="#"><img src="https://img.shields.io/badge/HTML5-E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"></a>
    <a href="#"><img src="https://img.shields.io/badge/CSS3-1572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"></a>
    <a href="#"><img src="https://img.shields.io/badge/JavaScript-F7DF1E.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"></a>
    <br>
    <a href="#"><img src="https://img.shields.io/badge/Status-Production_Ready-22C55E.svg?style=for-the-badge" alt="Status"></a>
    <a href="#"><img src="https://img.shields.io/badge/Version-2.0.0-blue.svg?style=for-the-badge" alt="Version"></a>
    <a href="https://github.com/AradhyaMalaviya/MED-AI/stargazers"><img src="https://img.shields.io/github/stars/AradhyaMalaviya/MED-AI?style=for-the-badge&color=yellow" alt="Stars"></a>
    <a href="https://github.com/AradhyaMalaviya/MED-AI/issues"><img src="https://img.shields.io/github/issues/AradhyaMalaviya/MED-AI?style=for-the-badge" alt="Issues"></a>
    <a href="#-contribution-guide"><img src="https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg?style=for-the-badge" alt="Contributions Welcome"></a>
  </p>
</div>

---

> [!CAUTION]
> **Clinical Disclaimer & Regulatory Warning:** MediCare AI is an educational, informational product concept and research demonstration. It is **not** a cleared medical device, diagnostic utility, or replacement for professional clinical care. Do not make any changes to medications, dosage, or treatments based on its output. Always consult a qualified medical provider for health concerns.

---

## 📖 Table of Contents

- [Hero Section](#-hero-section)
- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [UI Preview & Screenshots](#-ui-preview--screenshots)
- [Project Architecture](#-project-architecture)
- [Tech Stack](#-tech-stack)
- [Folder Structure](#-folder-structure)
- [Installation](#-installation)
- [Usage Guide](#-usage-guide)
- [AI Workflow](#-ai-workflow)
- [Model Information](#-model-information)
- [API Documentation](#-api-documentation)
- [Configuration & Environment Variables](#-configuration--environment-variables)
- [Security Features](#-security-features)
- [Performance](#-performance)
- [Future Improvements](#-future-improvements)
- [Contribution Guide](#-contribution-guide)
- [License & Acknowledgements](#-license--acknowledgements)

---

## 🦸‍♂️ Hero Section

**What is it?**  
MediCare AI is a Machine Learning-powered Personalized Medicine Recommendation System. Delivered as a responsive web application and interactive mobile prototype, it turns basic patient metrics and symptoms into actionable health insights.

**Why does it exist?**  
Patients and frontline healthcare workers often lack rapid access to preliminary diagnostic guidance. Current approaches require specialist consultations that may not be immediately available, especially in underserved areas.

**What problem does it solve?**  
It provides **fast, evidence-informed preliminary assessments** to support clinical triage. By predicting potential diseases and recommending contextual lifestyle and medical advice, it bridges the gap between raw data and actionable healthcare steps.

**Who is it for?**  
* **Patients:** Seeking a preliminary health assessment before a doctor's visit.
* **Frontline Health Workers:** Nurses and community health aides needing a rapid triage tool.
* **Developers & ML Engineers:** Technical teams looking for a robust, production-ready AI pipeline architecture.

---

## 🔎 Project Overview

MediCare AI transforms a small set of user inputs—demographics (age, gender), physical symptoms (fever, cough, fatigue, breathing difficulty), and clinical indicators (blood pressure, cholesterol)—into a comprehensive diagnostic forecast. 

The system utilizes a trained `scikit-learn` Random Forest Classifier that predicts 9 distinct disease classes. It calculates a contextual risk level, provides a confidence-ranked list of top probabilities, and queries a rich, external JSON database to return tailored medicine recommendations and lifestyle advice. The backend is built with Python and Flask, thoroughly tested, containerized with Docker, and includes enterprise-grade observability (Prometheus metrics and Sentry error tracking).

---

## ✨ Key Features

### 🧠 AI Features
* **Random Forest Classifier:** Robust machine learning model trained on clinical datasets.
* **9 Disease Classes:** Predicts Asthma, Bronchitis, Diabetes, Hypertension, Influenza, Migraine, Osteoporosis, Stroke, and "Other".
* **Zero Training-Serving Skew:** Preprocessing (StandardScaler) is perfectly consolidated inside the sklearn `Pipeline` artifact.
* **Top-5 Probability Distribution:** Returns not just the primary diagnosis, but the top 5 most likely conditions with confidence scores.

### 🏥 Healthcare Features
* **Medicine Recommendation Engine:** 100% database coverage mapping every predicted disease to specific medications.
* **Contextual Risk Assessment:** Automatically calculates Low, Medium, or High risk based on symptom combinations and vitals.
* **Lifestyle Interventions:** Provides actionable care advice alongside medicinal recommendations.

### 💻 User Experience (Mobile & Web)
* **Interactive Symptom Wizard:** A 3-step, consent-based onboarding process for data collection.
* **Health History Dashboard:** Visualizes local forecasting records in a chronological timeline with SVG trend charts.
* **Care Locator Map:** Interactive grid of local clinics with simulated appointment slot reservation.
* **Theming:** Full Light and Dark mode support built on CSS variables.

### 🛡️ Security & Observability
* **PHI Sanitization:** Patient Identifiable Information (age, gender) is strictly scrubbed from all application logs.
* **Prometheus Metrics:** In-memory tracking of request totals, prediction counts, and latency averages.
* **Degraded Health Reporting:** The `/health` endpoint actively monitors model artifacts and reports `503` if the system cannot safely serve predictions.

---

## 📸 UI Preview & Screenshots

The system ships with two frontend experiences: a production-ready Flask Web Portal and a visionary Mobile App Prototype (written in HTML/CSS/JS).

| Splash & Consent | Symptom Wizard | Results & Recommendations | Care Locator |
| :---: | :---: | :---: | :---: |
| ![Splash Placeholder](https://via.placeholder.com/200x400/0f172a/6366f1?text=Splash+Screen) | ![Wizard Placeholder](https://via.placeholder.com/200x400/0f172a/6366f1?text=Symptom+Wizard) | ![Results Placeholder](https://via.placeholder.com/200x400/0f172a/6366f1?text=Diagnostic+Results) | ![Care Placeholder](https://via.placeholder.com/200x400/0f172a/6366f1?text=Clinic+Map) |

* **Splash & Onboarding:** Features a formal compliance check and legal disclaimers.
* **Symptom Wizard:** Beautifully crafted card-based symptom selectors.
* **Results View:** Displays confidence percentage bars, risk badges (green/yellow/red), and medication grids.
* **Care Locator & Dashboard:** Integrated mapping for local clinics and health history timeline tracking.

> **Note:** You can experience the mobile prototype interactively by opening [`Prototype/medicare-ai-mobile-app-prototype.html`](file:///C:/Users/deepa/Downloads/NEW%20PROJECT/Prototype/medicare-ai-mobile-app-prototype.html) in your browser!

---

## 🏗️ Project Architecture

The application is decoupled into six highly focused components to ensure reliability, security, and accuracy.

```mermaid
flowchart TD
    %% Define styles matching Indigo/Teal theme
    classDef user fill:#eef2ff,stroke:#6366f1,stroke-width:2px,color:#0f172a;
    classDef backend fill:#f0fdfa,stroke:#14b8a6,stroke-width:2px,color:#0f172a;
    classDef storage fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#0f172a;
    classDef error fill:#fef2f2,stroke:#ef4444,stroke-width:2px,color:#0f172a;

    A[Browser / Mobile Prototype]:::user -->|POST /predict JSON| B[app.py API Layer]:::backend
    B --> C{1. Input Validator}:::backend
    C -->|Invalid Fields| D[HTTP 400 Bad Request]:::error
    C -->|Valid Fields| E[2. Feature Preprocessor]:::backend
    E -->|Convert to DataFrame| F[3. Prediction Engine]:::backend
    F -->|Consolidated StandardScaler| G[Pipeline best_model.pkl]:::backend
    G -->|RandomForest inference| H[Disease label + top-5 probabilities]:::backend
    H --> I[4. Result Builder]:::backend
    I -->|disease_encoder.pkl decode| J[Decoded Disease Label]:::backend
    I -->|Calculate Risk Level| K[Risk Rules Heuristics]:::backend
    I -->|Query medicine_db.json| L[(medicine_db.json)]:::storage
    J & K & L --> M[Assemble Response Payload]:::backend
    M -->|JSON Response| A
    B -.->|Telemetry Logs| N[5. Observability Middleware]:::backend
    B -.->|Environment Config| O[6. Configuration Layer]:::backend
```

1. **Frontend:** Collects inputs and visualizes predictions via REST.
2. **Input Validator:** Ensures payloads are strictly within clinical boundaries (e.g. age $0-120$).
3. **Feature Preprocessor:** Safely wraps data into pandas DataFrames.
4. **Prediction Engine:** Executes `predict_proba` and decodes target labels.
5. **Result Builder:** Applies risk heuristics and maps diseases to treatments.
6. **Config Layer:** Manages environment toggles (CORS, Sentry, Metrics).

---

## 💻 Tech Stack

**Backend & API**
* [Python 3.11](https://www.python.org/)
* [Flask 3.1.3](https://flask.palletsprojects.com/) (Routing & API)
* [Flask-CORS](https://flask-cors.readthedocs.io/) (Security)
* [Gunicorn](https://gunicorn.org/) (Production WSGI Server)

**Machine Learning**
* [scikit-learn 1.8.0](https://scikit-learn.org/) (Modeling & Pipelines)
* [pandas 3.0.3](https://pandas.pydata.org/) (Data structures)
* [NumPy 2.4.6](https://numpy.org/) (Array processing)
* [joblib 1.5.3](https://joblib.readthedocs.io/) (Model Serialization)

**Frontend**
* HTML5, CSS3 (CSS Variables, Glassmorphism)
* Vanilla JavaScript (ES6 Modules, Fetch API)
* Fonts: *Outfit*, *Inter*, *JetBrains Mono*

**Quality & Deployment**
* [Docker](https://www.docker.com/) & Docker Compose
* [pytest](https://docs.pytest.org/) & pytest-cov (Testing)
* [Ruff](https://docs.astral.sh/ruff/) (Lightning-fast linting)
* GitHub Actions (CI/CD)
* Prometheus (Metrics) & Sentry (Error tracking)

---

## 📁 Folder Structure

```text
NEW PROJECT/
├── .github/workflows/         # CI/CD pipelines (ci.yml)
├── docs/                      # Technical references (API, Architecture, Quality Gates)
├── documentations/            # Detailed planning, PRDs, bug remediation reports
├── Prototype/                 # Standalone interactive mobile HTML concepts
│   └── medicare-ai-mobile-app-prototype.html
├── Medicine_Recommendation_System.ipynb      # ML Research and training notebooks
└── Personalized Healthcare & Medicine Recommendation System (Data ScienceML based)/
    └── medicare/medicare/     # 🚀 Runnable Application Root
        ├── app.py             # Flask API, routing, and observability
        ├── config.py          # Environment configuration loader
        ├── train_model.py     # Offline ML pipeline training script
        ├── best_model.pkl     # Consolidated StandardScaler + RF model
        ├── disease_encoder.pkl# Label decoder
        ├── medicine_db.json   # Externalized recommendations database
        ├── Cleaned_Dataset.csv# Raw training data
        ├── Dockerfile         # Production container definition
        ├── docker-compose.yml # Local cluster orchestration
        ├── tests/             # 59 Pytest unit and integration tests
        ├── static/            # CSS, JS, and Images
        └── templates/         # Server-rendered HTML (index, about, contact)
```

---

## 🚀 Installation

Ensure you have Python 3.11+ and Git installed. For containerized workflows, install Docker Desktop.

> [!TIP]
> **Always run commands from the runnable application root!** 

### 1. Clone & Navigate
```bash
git clone https://github.com/AradhyaMalaviya/MED-AI.git
cd "MED-AI/Personalized Healthcare & Medicine Recommendation System (Data ScienceML based)/medicare/medicare"
```

### 2. Setup Virtual Environment & Dependencies

<details>
<summary><strong>Windows (PowerShell)</strong></summary>

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```
</details>

<details>
<summary><strong>macOS / Linux (Bash)</strong></summary>

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -r requirements.txt
```
</details>

### 3. Configuration & Startup
```bash
# Copy the environment template
cp .env.example .env

# Start the Flask development server
python app.py
```

Open [http://localhost:5000](http://localhost:5000) in your browser.

### 🐳 Docker Installation
To run the production-ready Gunicorn cluster:
```bash
docker compose up --build
```
This builds the image, starts Gunicorn with 2 workers and 2 threads, and runs a health check every 30 seconds.

---

## 🖱️ Usage Guide

1. **Access the Portal:** Open the web app at `http://localhost:5000`.
2. **Input Demographics:** Enter the patient's Age and select Gender.
3. **Select Symptoms:** Toggle switches for Fever, Cough, Fatigue, and Difficulty Breathing.
4. **Input Clinical Metrics:** Select ranges for Blood Pressure and Cholesterol.
5. **Analyze:** Click the "Predict" button.
6. **Review Results:** The UI will instantly display:
   * The predicted disease and confidence score.
   * The calculated risk level (Low/Medium/High).
   * A tailored list of medicines and actionable lifestyle advice.

---

## ⚙️ AI Workflow

When you click "Predict", the following lifecycle occurs in under 100ms:
1. **Input Validation:** Payload is checked for malicious entries and boundary limits (e.g. negative age).
2. **Pipeline Preprocessing:** The data is transformed by a `StandardScaler` that is *baked directly* into the scikit-learn model artifact, ensuring zero training-serving skew.
3. **Prediction:** The Random Forest executes `predict_proba()` to generate confidence scores across all 9 disease classes.
4. **Sorting:** The top 5 probabilities are isolated.
5. **Recommendation Lookup:** The winning class string is used as a key to query `medicine_db.json`.
6. **Result Generation:** The combined ML outputs and database medical guidance are bundled into a JSON payload and returned to the frontend.

---

## 📊 Model Information

* **Algorithm:** Random Forest Classifier (`sklearn.ensemble.RandomForestClassifier`).
* **Dataset:** 349 patient records (`Cleaned_Dataset.csv`).
* **Features Used:** `age`, `gender`, `fever`, `cough`, `fatigue`, `difficulty_breathing`, `blood_pressure`, `cholesterol_level`.
* **Important Fixes:** Historical leakage variables (`outcome_variable` and `risk_level`) were aggressively removed from the training pipeline to ensure the model makes honest predictions for new patients (Resolved as BUG-101).
* **Limitations:** The dataset is small (349 rows). Predictions are purely statistical probabilities based on restricted data, not deterministic medical facts.

---

## 🔌 API Documentation

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/predict` | Primary inference endpoint. Accepts 8 features, returns prediction, risk, top 5, and medicine JSON. |
| `GET` | `/health` | Infrastructure check. Returns `200 OK` if pickles are loaded, `503 Service Unavailable` if degraded. |
| `GET` | `/models` | Lists available loaded models and total predictable classes. |
| `GET` | `/metrics` | Exposes Prometheus-formatted counters for latency, exceptions, and requests. |

*(Detailed schemas are available in [docs/api.md](file:///C:/Users/deepa/Downloads/NEW%20PROJECT/docs/api.md))*

---

## 🔧 Configuration & Environment Variables

Create a `.env` file in the application root.

| Variable | Default | Required? | Description |
| :--- | :--- | :---: | :--- |
| `HOST` | `0.0.0.0` | No | Interface to bind the server to. |
| `PORT` | `5000` | No | HTTP Port for the application. |
| `DEBUG` | `false` | No | Enable Flask debug mode (Keep `false` in prod). |
| `MODEL_PATH` | `./best_model.pkl` | No | Path to the ML Pipeline artifact. |
| `ENCODER_PATH` | `./disease_encoder.pkl`| No | Path to the label encoder artifact. |
| `MEDICINE_DB_PATH` | `./medicine_db.json` | No | Path to the recommendation DB. |
| `ALLOWED_ORIGINS`| `*` | No | Comma-separated CORS allowlist. |
| `LOG_LEVEL` | `INFO` | No | Python logging verbosity. |
| `ENABLE_METRICS` | `true` | No | Toggles the `/metrics` endpoint. |
| `SENTRY_DSN` | `""` | No | Sentry project DSN for error tracking. |

---

## 🔒 Security Features

1. **PHI Protection (BUG-107):** Patient Identifiable Information (like Age and Gender) are aggressively scrubbed from all server logs.
2. **Input Validation:** Strict type casting and bounds checking on the `/predict` route prevents malformed injections.
3. **CORS Hardening:** `Flask-CORS` is implemented and restrictable via the `ALLOWED_ORIGINS` environment variable.

---

## ⚡ Performance

* **In-Memory Loading:** Pickles (`best_model.pkl`, `disease_encoder.pkl`) and the `medicine_db.json` database are loaded into RAM once at startup, completely eliminating disk I/O latency during inference.
* **Gunicorn Concurrency:** The Docker image utilizes Gunicorn configured with multiple workers and threads, allowing concurrent handling of ML predictions.
* **Pipeline Consolidation:** Combining the StandardScaler and RandomForest into a single pipeline step avoids redundant memory iterations.

---

## 🗺️ Future Improvements (Roadmap)

- [x] Consolidate Preprocessing pipelines (Zero-Skew)
- [x] Isolate and externalize Medicine Database to JSON
- [x] Dockerize and configure Gunicorn
- [x] Implement Prometheus Metrics & Request timing
- [ ] **Cloud Deployment:** Deploy the containerized application to Google Cloud Run (Serverless).
- [ ] **Auth Layer:** Implement JWT authentication for API rate-limiting.
- [ ] **NLP Integration:** Parse symptoms from free-text descriptions.
- [ ] **Database Migration:** Move `medicine_db.json` to PostgreSQL or MongoDB for dynamic updates.

---

## 🤝 Contribution Guide

We welcome contributions to make MediCare AI better!

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/amazing-feature`.
3. Install development dependencies: `pip install -r requirements-dev.txt`.
4. Run the quality gates before committing:
   * **Lint:** `python -m ruff check .`
   * **Test:** `python -m pytest --cov=medicare --cov-fail-under=80`
5. Commit changes: `git commit -m 'feat: Add amazing feature'`.
6. Push and open a Pull Request!

---

## 📄 License & Acknowledgements

**License:** Distributed under the MIT License. See `LICENSE` for more information.

**Acknowledgements:**
* [scikit-learn](https://scikit-learn.org/) for the incredible machine learning ecosystem.
* [Flask](https://flask.palletsprojects.com/) for a beautiful micro-framework.
* [Shields.io](https://shields.io/) for the repository badges.
* Inspiration from modern clinical UI paradigms and medical research datasets.

---
<div align="center">
  <sub>Built with care by the MediCare AI Diagnostic Engineering Team.</sub>
</div>
