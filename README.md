# EcoX Watch: AI-Powered Illegal Waste Dumping Detection & Evidence Capture System

EcoX Watch is an AI-powered surveillance system developed to detect and prevent illegal garbage dumping using CCTV cameras. The system leverages a custom-trained YOLOv8 model running on a CPU-optimized FastAPI backend to identify people involved in unauthorized waste disposal, capture evidence, and generate real-time alerts. With an interactive React dashboard, authorities can monitor incidents, manage evidence, analyze violation trends, and respond quickly to maintain cleaner public spaces and support smart city initiatives.

---

## 🚀 Key Features

- 🎥 Real-time CCTV monitoring using Computer Vision.
- 🤖 Custom YOLOv8 model trained to detect people and illegally dumped waste.
- 🚨 Instant alert generation when an illegal dumping event is detected.
- 📸 Automatic evidence capture with timestamp and violation details.
- 🗄️ SQLite-based local evidence management system.
- 📊 Interactive React dashboard for analytics and monitoring.
- 🗺️ Map-based incident visualization.
- 👤 Local face registry simulation for identity verification.
- 🧹 Automatic deletion of expired evidence to optimize storage.
- 🐳 Docker support for simplified deployment.

---

## 👨‍💻 Team Members & Contributions

| Team Member | Role | Contributions |
|-------------|------|---------------|
| **Parv Kajla** | **Team Lead & Edge-AI Backend Developer** | • Led the complete project development and architecture.<br>• Trained and calibrated the custom YOLOv8 model.<br>• Developed the FastAPI backend for AI inference.<br>• Engineered the Spatio-Temporal State Machine Drop Tracker for accurate illegal dumping detection. |
| **Pari Rastogi** | **Database Administrator** | • Managed the local SQLite database.<br>• Developed alert management and SMS simulation modules.<br>• Integrated Face API based real-time biometric face registry system. |
| **Anshul Pandey** | **Spatial Analytics & Database Administrator** | • Developed the MapLibre + Deck.gl based 3D telemetry visualization engine.<br>• Assisted in spatial analytics and database management. |
| **Vayu Nandan Tripathi** | **Full Stack Developer & UI/UX Designer** | • Designed the responsive glassmorphism dashboard interface.<br>• Developed frontend components and improved overall user experience. |

---

## 📂 Project Structure

```text
EcoX Watch/
├── src/                      # React frontend source files
├── public/                   # Static frontend assets
├── backend/
│   ├── YOLO-Waste-Detection/
│   │   └── best_model.pt
│   ├── api.py
│   ├── evidence.db
│   └── Dockerfile
├── evidence/
├── docker-compose.yml
├── index.html
├── package.json
├── .gitignore
├── .env.example
└── README.md
```

---

## 📋 Prerequisites

Before running the project locally, install:

- Node.js (v18+)
- npm (v9+)
- Python (v3.10+)
- Git

---

## 🛠️ Local Installation & Setup

### 1️⃣ Configure Environment Variables

```bash
cp .env.example .env
```

Update the `.env` file with your required API keys and project configuration.

---

### 2️⃣ Run the Backend

Create a virtual environment

```bash
python -m venv .venv
```

Activate it

Windows

```bash
.venv\Scripts\Activate.ps1
```

Linux/macOS

```bash
source .venv/bin/activate
```

Install dependencies

```bash
pip install -r backend/YOLO-Waste-Detection/requirements.txt
```

Start the API

```bash
python backend/api.py
```

Backend URL

```
http://localhost:8000
```

Swagger Documentation

```
http://localhost:8000/docs
```

---

### 3️⃣ Run the Frontend

Install packages

```bash
npm install
```

Run

```bash
npm run dev
```

Frontend URL

```
http://localhost:5173
```

---

## 🐳 Docker Deployment

```bash
docker compose up --build
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/detect` | Performs YOLOv8 inference on uploaded image. |
| POST | `/api/evidence` | Stores evidence in SQLite database. |
| GET | `/api/evidence` | Retrieves all recorded evidence. |
| PATCH | `/api/evidence/{case_id}/status` | Updates case status. |
| GET | `/api/db-files` | Synchronizes local face registry. |

---

## 🛠️ Tech Stack

- React.js
- FastAPI
- Python
- YOLOv8
- OpenCV
- SQLite
- MapLibre GL
- Deck.gl
- Docker

---

## 🎯 Project Objective

EcoX Watch aims to reduce illegal garbage dumping through AI-powered CCTV surveillance. By automatically detecting violations, collecting evidence, and notifying authorities in real time, the system helps municipalities improve cleanliness, enforce environmental regulations, and build smarter, more sustainable cities.

---

## 🤝 Acknowledgements

Developed with ❤️ by **Team Vidhwan**

**Team Members**

- Parv Kajla
- Pari Rastogi
- Anshul Pandey
- Vayu Nandan Tripathi

---

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for more details.
