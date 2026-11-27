# SafePassage – AI-Powered Urban Safety & Risk Prediction Platform

**Intelligent Risk Prediction. Safer Routes. Faster Emergency Response.**

SafePassage is an AI-powered urban risk prediction, personal safety, and emergency management platform designed to improve the safety of domestic and international tourists and night shift workers across India.

The platform combines machine learning, geospatial analytics, historical crime intelligence, and emergency response workflows to identify potentially high-risk locations, recommend safer travel routes, and support users during emergencies.

By analyzing historical crime records from the National Crime Records Bureau (NCRB), Indian police datasets, and crime statistics across 53 metropolitan cities, SafePassage generates spatial and temporal risk scores ranging from 0 to 100 and classifies locations into three risk categories:

- **Low Risk:** Relatively lower estimated crime risk.
- **Medium Risk:** Moderate estimated crime risk requiring additional awareness.
- **High Risk:** Elevated estimated crime risk requiring increased caution.

SafePassage aims to make urban mobility safer through data-driven risk intelligence, proactive safety monitoring, and accessible emergency assistance.

---

## 1. Problem Statement

Tourists and night shift workers frequently navigate unfamiliar or poorly understood urban environments, particularly during late-night hours.

Traditional navigation applications primarily optimize for distance and travel time rather than personal safety. They generally do not integrate localized crime patterns, temporal risk variations, tourist-specific vulnerabilities, or employee commute monitoring into route recommendations.

SafePassage addresses these challenges through an integrated safety platform that provides:

- Historical crime-based urban risk assessment.
- Time-aware location risk prediction.
- Safety-oriented route recommendations.
- Tourist-specific safety information.
- Automated night shift check-ins.
- Emergency SOS and escalation workflows.
- Employer visibility into workforce safety.
- Centralized incident and risk-zone management.

---

## 2. Key Features

### 2.1 Tourist Safety Portal

The tourist portal provides safety intelligence and emergency resources for domestic and international travelers exploring Indian cities.

| Feature | Description |
|---|---|
| Interactive Risk Map | Leaflet.js-based map displaying urban risk zones and crime heatmap layers. |
| Safe Route Navigator | Recommends routes that consider historical crime patterns, road lighting, and population activity where reliable data is available. |
| City-Wise Scam Warnings | Displays curated and crowdsourced alerts about common tourist scams. |
| Cultural Safety Guide | Provides regional customs, temple etiquette, attire guidelines, and local travel rules. |
| Multilingual Translation | Provides translations of essential safety phrases into Hindi and regional Indian languages. |
| Emergency Directory | Provides quick access to emergency services, tourist helplines, and embassy contact information. |
| Journey Vault | Stores important travel information, including flight details, hotel addresses, insurance information, and emergency medical details. |

**Emergency Contact Directory**

| Service | Contact Number |
|---|---:|
| Emergency Response | 112 |
| Tourist Helpline | 1363 |
| Ambulance | 102 |

Emergency numbers should be verified against current official government guidance before deployment.

### 2.2 Night Shift Worker Portal

The worker portal focuses on employees who regularly travel during late-night and early-morning hours, including BPO employees, healthcare professionals, gig workers, and delivery personnel.

| Feature | Description |
|---|---|
| Commute Risk Scoring | Evaluates route risk using time of travel, historical night-time crime patterns, and available environmental information. |
| Automated Shift Check-Ins | Sends scheduled safety prompts during commute periods. |
| Safety Confirmation | Allows employees to confirm their safety or request assistance. |
| Automated Escalation | Initiates configured emergency notifications when a check-in is missed. |
| Safe Havens Locator | Identifies verified emergency support locations such as police stations, hospitals, and participating 24-hour establishments. |
| Worker Emergency SOS | Provides GPS-enabled emergency alerts with silent and loud alarm options. |

**Check-In Workflow**

1. A worker starts a scheduled commute or safety-monitoring session.
2. The platform schedules periodic check-in reminders.
3. The worker confirms their status using the safety confirmation option.
4. If a configured check-in window expires without confirmation, the system initiates the escalation workflow.
5. Emergency contacts and authorized employer safety personnel receive notifications according to configured policies.

### 2.3 Employer Fleet Dashboard

The employer dashboard helps organizations monitor the safety of employees working late-night and overnight shifts.

Key capabilities include:

- Live worker location monitoring with appropriate employee consent.
- Active shift and commute visibility.
- Missed check-in notification feed.
- Emergency SOS alert monitoring.
- Route safety verification.
- Identification of routes intersecting elevated-risk zones.
- Employee safety status monitoring.
- Incident and escalation history.

The dashboard is designed to support organizational duty-of-care operations while maintaining appropriate employee privacy and access controls.

### 2.4 Admin Command Center

The administrative command center provides centralized operational management for safety incidents, emergency alerts, risk zones, and regional safety information.

| Module | Description |
|---|---|
| Incident Triage | Review, verify, categorize, and resolve submitted incident reports. |
| SOS Operations | Monitor emergency alerts, reported coordinates, alarm modes, and acknowledgment timestamps. |
| Risk Zone Management | Create and modify geographical risk polygons and city-level risk information. |
| Safe Zone Management | Maintain verified safe locations and emergency support points. |
| Cultural Safety CMS | Manage regional customs, travel guidance, and cultural information. |
| Scam Alert CMS | Publish and update location-specific scam warnings. |
| Audit Logging | Maintain records of administrative actions and incident management activities. |

**Supported Incident Categories**

- Theft
- Scam
- Assault
- Harassment
- Medical Emergency

Incident reports may include descriptions, photographs, timestamps, and geographical coordinates.

---

## 3. Machine Learning & Risk Intelligence Pipeline

The SafePassage machine learning pipeline processes historical crime datasets and engineered geographical and temporal features to estimate urban safety risk.

The primary implementation is organized around `ml_pipeline.py` and the trained model artifacts stored in `ml-models/`.

### 3.1 Data Sources

The project uses the following datasets as described in the data pipeline:

| Dataset | Description |
|---|---|
| `Crime in India.csv` | State-level IPC cognizable crime statistics from 2020–2022, including population information. |
| `IPC Crimes in 53 Metropolitan Cities During 2023.xlsx` | City-level crime distribution across 53 metropolitan cities. |
| `crime with names_dataset_india.csv` | Granular crime records containing timestamps and severity information. |
| `NCRB Crimes against Foreigners in India (2014–2022)` | Historical crime indicators relevant to foreign tourist safety. |

Dataset availability, licensing, source provenance, geographical coverage, and temporal consistency should be validated before model training or production use.

### 3.2 Feature Engineering

The pipeline uses ten engineered features to represent crime patterns, geographical characteristics, and user-specific vulnerability factors.

| No. | Feature | Description |
|---:|---|---|
| 1 | `Total_Crimes` | Total recorded crime volume in the geographical area. |
| 2 | `Avg_Severity` | Weighted severity score based on recorded offense categories. |
| 3 | `Night_Crime_Ratio` | Proportion of recorded crimes occurring between 10:00 PM and 5:00 AM. |
| 4 | `Weekend_Crime_Ratio` | Proportion of recorded crimes occurring during weekends. |
| 5 | `Police_Deployment` | Police station density within the geographical sector. |
| 6 | `Case_Closure_Rate` | Indicator derived from police charge-sheeting and case-resolution statistics. |
| 7 | `State_Crime_Rate` | Baseline state crime rate per 100,000 population. |
| 8 | `Population_Density` | Population density index for the geographical area. |
| 9 | `Tourist_Risk_Factor` | Feature representing additional tourist-related vulnerability. |
| 10 | `Night_Worker_Risk` | Feature representing late-shift worker vulnerability. |

### 3.3 Model Selection & Benchmark Results

Multiple classification algorithms were evaluated to identify a suitable model for urban risk categorization.

| Algorithm | Cross-Validation Score |
|---|---:|
| Random Forest Classifier | 96.0% ± 0.08 |
| Gradient Boosting | 92.0% |
| Support Vector Machine | 70.0% |
| Logistic Regression | 58.0% |

**Selected Model: Random Forest Classifier**

The Random Forest model is identified as the selected model in the supplied project configuration.

Reported benchmark results:

| Metric | Reported Result |
|---|---:|
| Test Accuracy | 100% |
| F1-Score | 1.00 |
| 5-Fold Cross-Validation Score | 96.0% ± 0.08 |

**Model Hyperparameters**

```python
RandomForestClassifier(
    n_estimators=100,
    max_depth=10,
    min_samples_split=2
)
```

The reported benchmark figures should be independently validated before being presented as evidence of real-world predictive performance. In particular, a 100% test accuracy warrants checks for data leakage, duplicate observations, train-test overlap, class imbalance, and geographical or temporal generalization.

### 3.4 Risk Classification

The model classifies geographical areas into three risk categories:

| Risk Category | Risk Score | Interpretation |
|---|---:|---|
| Low | 0–33 | Lower estimated risk based on available historical indicators. |
| Medium | 34–66 | Moderate estimated risk requiring additional awareness. |
| High | 67–100 | Higher estimated risk requiring increased caution. |

The exact score-generation and thresholding logic should follow the implementation in the prediction pipeline.

Risk scores represent model estimates based on available data. They should not be interpreted as guarantees of safety or as direct probabilities of an individual becoming a crime victim.

### 3.5 Pre-Trained Model Artifacts

The trained model artifacts are stored in the `ml-models/` directory.

| File | Purpose |
|---|---|
| `safepassage_risk_model.pkl` | Serialized Random Forest risk classification model. |
| `scaler.pkl` | Fitted StandardScaler for feature normalization. |
| `label_encoder.pkl` | Encodes the Low, Medium, and High risk classes. |
| `feature_columns.pkl` | Maintains the expected feature order for inference. |
| `prediction_function.py` | Contains the `SafePassagePredictor` inference class. |
| `plots/` | Contains precomputed exploratory data analysis and visualization outputs. |

### 3.6 Prediction Workflow

The inference pipeline follows this general workflow:

1. Receive geographical and contextual input features.
2. Validate and prepare the input data.
3. Arrange features in the expected training order.
4. Apply the fitted feature scaler.
5. Pass the transformed features to the trained Random Forest classifier.
6. Decode the predicted class using the label encoder.
7. Generate the corresponding risk category and score according to the implemented scoring logic.
8. Return the prediction to the backend for display and further processing.

---

## 4. System Architecture

SafePassage follows a modular architecture that connects user-facing portals, Django backend services, machine learning inference, geographical services, and emergency management workflows.

```mermaid
flowchart TB
    subgraph Users["User Applications"]
        T["Tourist Portal"]
        W["Night Shift Worker Portal"]
        E["Employer Dashboard"]
        A["Admin Command Center"]
    end

    subgraph Backend["Django Backend"]
        API["Django REST Framework"]
        AUTH["Authentication & Authorization"]
        CORE["Safety Management Services"]
        RISK["Risk Assessment Service"]
        SOS["Emergency & SOS Management"]
        INCIDENT["Incident Management"]
    end

    subgraph Intelligence["Machine Learning Pipeline"]
        DATA["Crime Dataset Processing"]
        FE["Feature Engineering"]
        RF["Random Forest Classifier"]
        PRED["SafePassagePredictor"]
    end

    subgraph Geo["Geospatial Services"]
        MAP["Leaflet.js / OpenStreetMap"]
        ROUTE["Safe Route Processing"]
        ZONE["Risk & Safe Zone Management"]
    end

    subgraph Storage["Data Storage"]
        DB[("SQLite / PostgreSQL")]
        MODELS[("ML Model Artifacts")]
    end

    T --> API
    W --> API
    E --> API
    A --> API

    API --> AUTH
    API --> CORE
    CORE --> RISK
    CORE --> SOS
    CORE --> INCIDENT

    RISK --> PRED
    DATA --> FE
    FE --> RF
    RF --> PRED
    MODELS --> PRED

    CORE --> ROUTE
    ROUTE --> MAP
    ZONE --> MAP

    CORE --> DB
    RISK --> DB
    SOS --> DB
    INCIDENT --> DB
```

### Architecture Components

| Component | Responsibility |
|---|---|
| Tourist Portal | Provides risk maps, safer route discovery, travel guidance, and emergency resources. |
| Worker Portal | Handles commute safety, scheduled check-ins, and emergency SOS. |
| Employer Dashboard | Supports workforce safety monitoring and emergency escalation. |
| Admin Command Center | Manages incidents, SOS alerts, geographical risk zones, and safety content. |
| Django Backend | Provides application logic, authentication, APIs, and workflow orchestration. |
| ML Pipeline | Processes crime data, engineers features, and trains classification models. |
| Prediction Service | Loads trained artifacts and generates risk predictions. |
| Geospatial Layer | Displays risk zones and supports geographical route-related functionality. |
| Database | Stores users, incidents, shifts, check-ins, risk zones, and other application records. |

---

## 5. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3.10+ |
| Backend Framework | Django 5.1.5 |
| REST API | Django REST Framework |
| Real-Time Communication | Django Channels |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Model Serialization | Joblib |
| Data Visualization | Matplotlib, Seaborn |
| Mapping | Leaflet.js, OpenStreetMap |
| Frontend | Django Templates |
| UI Framework | Bootstrap 5 |
| Icons | Font Awesome |
| Database | SQLite3, PostgreSQL |
| Geospatial Data | Geographical coordinates and spatial risk zones |

---

## 6. Project Structure

The following directory tree represents the intended high-level organization. Adjust it to reflect the actual repository before publishing.

```text
SafePassage/
│
├── apps/
│   ├── users/
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── serializers.py
│   │   └── ...
│   │
│   ├── tourist/
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── ...
│   │
│   ├── workers/
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── ...
│   │
│   ├── employers/
│   │   ├── models.py
│   │   ├── views.py
│   │   └── ...
│   │
│   ├── admin_control/
│   │   ├── models.py
│   │   ├── views.py
│   │   └── ...
│   │
│   └── ...
│
├── templates/
│   ├── tourist_*.html
│   ├── worker_*.html
│   ├── employer_dashboard.html
│   └── admin_control/
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── datasets/
│   ├── Crime in India.csv
│   ├── IPC Crimes in 53 Metropolitan Cities During 2023.xlsx
│   ├── crime with names_dataset_india.csv
│   └── ...
│
├── ml-models/
│   ├── safepassage_risk_model.pkl
│   ├── scaler.pkl
│   ├── label_encoder.pkl
│   ├── feature_columns.pkl
│   ├── prediction_function.py
│   └── plots/
│
├── ml_pipeline.py
├── manage.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

## 7. Database Schema

The platform's database is designed to support user safety, employee commute monitoring, incident reporting, and geographical risk management.

The following are the principal entities described for the project:

| Model | Purpose |
|---|---|
| `SafePassageUser` | Stores user accounts and relevant user profile information. |
| `RiskZone` | Maintains geographical risk areas and associated risk classifications. |
| `EmergencyAlert` | Stores SOS events, alert status, coordinates, and acknowledgment information. |
| `Shift` | Represents worker shift and commute schedules. |
| `CheckIn` | Records scheduled safety confirmations and missed check-in events. |
| `SafeHaven` | Stores verified emergency support locations. |
| `IncidentReport` | Maintains submitted incidents, categories, evidence, and geographical information. |
| `CulturalGuide` | Stores regional cultural guidance and safety information. |

Actual model fields, foreign keys, indexes, and relationships should be documented from the implemented Django models.

---

## 8. API Documentation

SafePassage uses Django REST Framework to expose backend functionality to the different stakeholder portals.

The following API groups describe the intended application capabilities. Replace illustrative paths with the actual routes registered in the project.

| Module | Example Endpoint | Purpose |
|---|---|---|
| Authentication | `/api/auth/register/` | Register a new user. |
| Authentication | `/api/auth/login/` | Authenticate a user. |
| User Profile | `/api/users/me/` | Retrieve user profile information. |
| Risk Assessment | `/api/risk/predict/` | Generate a geographical risk prediction. |
| Risk Assessment | `/api/risk/zones/` | Retrieve available risk zones. |
| Risk Map | `/api/risk/heatmap/` | Retrieve geographical risk visualization data. |
| Safe Routes | `/api/routes/safe/` | Request a safety-oriented route. |
| Scam Alerts | `/api/safety/scam-alerts/` | Retrieve local scam warnings. |
| Cultural Guide | `/api/safety/cultural-guides/` | Retrieve regional safety information. |
| Safe Havens | `/api/safety/safe-havens/` | Retrieve nearby emergency support locations. |
| Emergency SOS | `/api/emergency/sos/` | Submit an emergency alert. |
| Emergency SOS | `/api/emergency/alerts/` | Retrieve authorized emergency alert records. |
| Worker Shifts | `/api/workers/shifts/` | Manage worker shift information. |
| Check-Ins | `/api/workers/checkins/` | Submit or retrieve safety check-ins. |
| Incident Reports | `/api/incidents/` | Submit and manage incident reports. |
| Employer Dashboard | `/api/employer/dashboard/` | Retrieve workforce safety information. |
| Admin Risk Zones | `/api/admin/risk-zones/` | Manage geographical risk zones. |

---

## 9. Installation & Setup

### Prerequisites

Install the following software:

- Python 3.10 or later.
- pip.
- Git.
- SQLite3 or PostgreSQL.
- A supported web browser.

### Step 1: Clone the Repository

### Step 2: Create a Virtual Environment

**Windows PowerShell**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root.

Example configuration:

```env
SECRET_KEY=replace-with-a-secure-secret-key
DEBUG=True

ALLOWED_HOSTS=localhost,127.0.0.1

DATABASE_URL=sqlite:///db.sqlite3
```

Use secure production-specific configuration for deployment. Never commit actual secret keys or credentials to GitHub.

### Step 5: Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Step 6: Create an Administrator Account

```bash
python manage.py createsuperuser
```

### Step 7: Start the Development Server

```bash
python manage.py runserver
```

Open the application:

```text
http://127.0.0.1:8000/
```

---

## 10. Machine Learning Pipeline Setup

The machine learning pipeline is responsible for preparing crime datasets, engineering features, training classification models, and generating model artifacts.

### Train the Models

If the training script and required datasets are available:

```bash
python ml_pipeline.py
```

### Expected Model Artifacts

After successful training, the pipeline is expected to generate or update:

```text
ml-models/
├── safepassage_risk_model.pkl
├── scaler.pkl
├── label_encoder.pkl
├── feature_columns.pkl
└── plots/
```

### Prediction Example

The `SafePassagePredictor` class provides the model inference interface.

An illustrative usage pattern is:

```python
from ml_models.prediction_function import SafePassagePredictor

predictor = SafePassagePredictor()

result = predictor.predict(input_features)

print(result)
```

The actual import path, constructor, input format, and method signature must match the implementation in `prediction_function.py`.

---

## 11. Privacy, Security & Responsible Use

Because SafePassage handles sensitive location and emergency information, privacy and security are fundamental requirements.

Recommended safeguards include:

- Obtain informed consent before collecting or sharing location information.
- Apply role-based access control to tourist, worker, employer, and administrator accounts.
- Restrict employer access to authorized employee safety information.
- Protect emergency contact information and medical details.
- Encrypt sensitive information in transit and at rest.
- Apply secure authentication and session management.
- Validate uploaded incident photographs and files.
- Maintain audit logs for administrative and emergency operations.
- Define retention policies for location history and incident records.
- Prevent unauthorized access to live tracking and SOS information.
- Provide clear controls for location-sharing permissions.
- Use verified sources for emergency contacts and safe-haven information.

### Important Risk Prediction Limitations

SafePassage provides data-driven risk estimates, not guarantees of personal safety.

Crime statistics may be incomplete, delayed, underreported, or geographically inconsistent. A low-risk classification does not mean a location is completely safe, and a high-risk classification does not establish that a crime will occur.

Model predictions should be regularly evaluated for accuracy, bias, data quality, and geographical generalization. Route recommendations should use verified road, lighting, and accessibility information where available.

---

## 12. Future Enhancements

Potential future development areas include:

- Real-time weather integration for commute risk assessment.
- Improved geospatial crime forecasting.
- Advanced route optimization using verified road-lighting and population data.
- Multilingual voice-based emergency assistance.
- Integration with verified police and emergency service systems.
- Automated anomaly detection for missed check-in patterns.
- Enhanced mobile application support.
- Privacy-preserving location analytics.
- Explainable AI for risk prediction.
- Continuous model evaluation and geographical bias monitoring.

---


