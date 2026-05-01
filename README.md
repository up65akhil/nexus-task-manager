# ⚡ NEXUS // MEDICAL_SYSTEM

A secure, full-stack medical dashboard and machine learning predictor wrapped in a custom cyberpunk neon UI. NEXUS provides authenticated access for medical professionals to manage patient records, track tasks, and run predictive ML models.

## 🚀 Features

* **Secure UPLINK (Authentication):** Robust JWT (JSON Web Token) authentication system ensuring that users only access their assigned patient data.
* **Patient Management:** Create, view, and manage secure patient records (Age, BMI, Risk Level) using an intuitive Streamlit dashboard.
* **Integrated ML Predictor:** Built-in machine learning endpoint to run health predictions directly from the dashboard.
* **Task Tracking:** Admin-level project and task management tools.
* **Cyberpunk UI:** Custom CSS injected into Streamlit for a dark, immersive, high-contrast neon aesthetic.

## 🛠️ Tech Stack

* **Frontend:** Streamlit, Python, HTML/CSS (Custom Styling)
* **Backend:** FastAPI, Uvicorn, Python
* **Database:** PostgreSQL (via SQLAlchemy ORM)
* **Authentication:** PyJWT, Passlib
* **Deployment:** Railway (Separate frontend and backend services)

## ⚙️ Local Setup & Installation

To run this project locally, you will need to start both the FastAPI backend and the Streamlit frontend.

### 1. Backend Setup (FastAPI)
Navigate to the backend directory and install the dependencies:
```bash
pip install fastapi uvicorn sqlalchemy psycopg2-binary pyjwt pydantic
Start the local server:

Bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
The backend API and Swagger UI will be available at http://localhost:8000/docs.

2. Frontend Setup (Streamlit)
Navigate to the frontend directory and install the dependencies:

Bash
pip install streamlit requests
Set the API URL to point to your local backend (Windows/Linux):

Bash
export API_URL="http://127.0.0.1:8000"
Start the frontend application:

Bash
streamlit run app.py
The dashboard will be available at http://localhost:8501.

🌐 Production Deployment
This project is configured for cloud deployment on Railway.

Database: Provision a PostgreSQL database on Railway.

Backend: Deploy the FastAPI code. Ensure the start command is set to uvicorn main:app --host 0.0.0.0 --port $PORT and clear any hardcoded public networking ports.

Frontend: Deploy the Streamlit code. Set an Environment Variable in Railway named API_URL that points to the public URL of your backend service.

👨‍💻 Author
Akhil Singh 

GitHub: @up65akhil 
