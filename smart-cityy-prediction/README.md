# 🏙 SmartCity AI — Urban Intelligence Platform

> AI-powered dashboard to predict Smart City classification using machine learning and 11 urban indicators.

![Tech Stack](https://img.shields.io/badge/Frontend-React%2018%20%2B%20Tailwind-06B6D4?style=flat-square)
![Backend](https://img.shields.io/badge/Backend-FastAPI%20%2B%20Python-009688?style=flat-square)
![ML](https://img.shields.io/badge/ML-RandomForest%20%7C%2090%25%20accuracy-4CAF50?style=flat-square)

---

## 📦 Project Structure

```
smartcity/
├── backend/
│   ├── main.py          # FastAPI routes
│   ├── model.py         # ML model (RandomForest) + synthetic data
│   ├── requirements.txt
│   └── Procfile         # Render deployment
│
└── frontend/
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── App.jsx
    │   ├── index.js
    │   ├── index.css
    │   └── components/
    │       ├── Navbar.jsx
    │       ├── Hero.jsx
    │       └── Dashboard.jsx
    ├── package.json
    └── tailwind.config.js
```

---

## 🚀 Local Development

### Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

API docs available at: http://localhost:8000/docs

### Frontend

```bash
cd frontend
npm install
echo "REACT_APP_API_URL=http://localhost:8000" > .env
npm start
```

App runs at: http://localhost:3000

---

## 🤖 ML Model

| Property        | Value                       |
|-----------------|-----------------------------|
| Algorithm       | Random Forest Classifier     |
| Training data   | 1,200 synthetic rows         |
| Features        | 11 urban indicators          |
| Test accuracy   | ~90%                        |
| Encoding        | Label encoding (transport)   |
| Scaling         | StandardScaler               |

### Input Features

| Feature              | Type    | Range       |
|----------------------|---------|-------------|
| population_density   | float   | 100–20,000  |
| literacy_rate        | float   | 0–100 (%)   |
| internet_penetration | float   | 0–100 (%)   |
| public_transport     | string  | Low/Med/High|
| aqi                  | float   | 0–500       |
| waste_management     | float   | 0–100 (%)   |
| water_supply         | float   | 0–100 (%)   |
| energy_consumption   | float   | 200–8,000   |
| gdp_per_capita       | float   | 1,000–100K  |
| crime_rate           | float   | 0–100       |
| smart_governance     | float   | 0–100 (%)   |

---

## 🌐 API Endpoints

### `POST /predict`

```json
// Request
{
  "population_density": 8000,
  "literacy_rate": 90,
  "internet_penetration": 85,
  "public_transport": "High",
  "aqi": 60,
  "waste_management": 88,
  "water_supply": 92,
  "energy_consumption": 1800,
  "gdp_per_capita": 45000,
  "crime_rate": 15,
  "smart_governance": 85
}

// Response
{
  "prediction": "Smart City",
  "confidence": 97.5,
  "probability_smart": 97.5,
  "probability_not_smart": 2.5,
  "feature_importance": {...},
  "insights": [...]
}
```

### `POST /predict-bulk`

Upload a CSV file with same column names → returns `predictions.csv`

### `GET /model-info`

Returns model metadata and accuracy.

---

## ☁️ Deployment

### Backend → Render

1. Push `backend/` folder to GitHub
2. Create new **Web Service** on [render.com](https://render.com)
3. Set:
   - **Build command**: `pip install -r requirements.txt`
   - **Start command**: `uvicorn main:app --host 0.0.0.0 --port $PORT`
4. Copy the Render URL (e.g. `https://smartcity-api.onrender.com`)

### Frontend → Vercel

1. Push `frontend/` folder to GitHub
2. Import on [vercel.com](https://vercel.com)
3. Add environment variable:
   - `REACT_APP_API_URL` = your Render URL
4. Deploy → Vercel auto-detects React

---

## 🎨 UI Features

- **Dark / Light mode toggle**
- **11 interactive sliders & dropdowns** with color-coded feedback
- **Real-time slider color** (green = good, amber = medium, red = poor)
- **4 dynamic charts** after prediction:
  - Bar chart — feature values
  - Radar chart — performance profile
  - Pie chart — probability distribution
  - Line chart — simulated trend
- **Feature importance** ranked bar visualization
- **AI-generated insights** (6 contextual insights per prediction)
- **CSV bulk upload** + **download results**
- **Loading animations** and error handling
- Fully **responsive** (mobile + desktop)

---

## 📋 CSV Bulk Upload Format

```csv
population_density,literacy_rate,internet_penetration,public_transport,aqi,waste_management,water_supply,energy_consumption,gdp_per_capita,crime_rate,smart_governance
8000,90,85,High,60,88,92,1800,45000,15,85
3000,55,40,Low,280,45,55,4200,8000,75,30
```
