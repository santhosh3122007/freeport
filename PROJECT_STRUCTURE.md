# 🏗️ Freeport AI - Complete Project Structure

```
freeport-ai/
│
├── 📱 FRONTEND (React Dashboard)
│   ├── src/
│   │   ├── components/        # UI components
│   │   ├── pages/            # Dashboard pages
│   │   ├── services/         # API integration
│   │   ├── hooks/            # Custom hooks
│   │   └── lib/              # Utilities
│   ├── package.json
│   └── vite.config.ts
│
└── 🤖 BACKEND (FastAPI + ML)
    ├── app.py                # 🚀 Main FastAPI server
    │                         #    - All API endpoints
    │                         #    - CORS configured
    │                         #    - Ready for ML integration
    │
    ├── train.py              # 🧠 ML Training Pipeline
    │                         #    - Auto-trains multiple models
    │                         #    - Selects best performer
    │                         #    - Saves models automatically
    │
    ├── requirements.txt      # 📦 Python dependencies
    │                         #    - FastAPI, scikit-learn
    │                         #    - XGBoost, LightGBM
    │                         #    - Prophet, pandas, numpy
    │
    ├── datasets/             # 🔥 PUT YOUR DATASETS HERE
    │   ├── README.md         #    - Detailed guide
    │   └── [your_data.csv]   #    - Your CSV/Excel files
    │
    ├── models/               # 💾 Trained models auto-saved here
    │   ├── .gitkeep
    │   └── [model_*.pkl]     #    - Trained model files
    │
    ├── results/              # 📊 Training results
    │   ├── .gitkeep
    │   └── [metadata_*.json] #    - Metrics & feature importance
    │
    ├── .env.example          # 🔐 Environment variables template
    ├── .gitignore            # 🚫 Git ignore rules
    ├── README.md             # 📖 Setup guide
    ├── setup.sh              # 🐧 Linux/Mac setup script
    └── setup.bat             # 🪟 Windows setup script

```

## 🎯 Project Overview

### Frontend (Already Complete ✅)
- **React + TypeScript** dashboard
- **Bloomberg-style** professional UI
- **All modules** implemented:
  - Dashboard home with KPIs
  - Data upload center
  - Market intelligence
  - AutoML engine
  - Portfolio optimizer
  - Risk heatmap
  - And more...

### Backend (Ready for ML Integration ✅)
- **FastAPI** RESTful API
- **ML training pipeline** ready
- **12+ API endpoints** matching PRD
- **AutoML support** structure
- **External API integration** ready

## 🔄 Data Flow

```
1. USER UPLOADS DATASET
   └─> datasets/sales_data.csv

2. TRAIN ML MODELS
   └─> python train.py
       ├─> Trains: Linear Reg, Random Forest, XGBoost, etc.
       ├─> Compares performance
       └─> Saves best model to models/

3. START API SERVER
   └─> python app.py
       └─> API running on http://localhost:8000

4. FRONTEND CONNECTS TO API
   └─> React app calls http://localhost:8000/predict
       └─> Gets real ML predictions

5. USER SEES RESULTS
   └─> Charts, predictions, insights displayed
```

## 📊 Supported ML Models

| Model | Type | Best For |
|-------|------|----------|
| **Linear Regression** | Regression | Simple trends |
| **Random Forest** | Ensemble | General purpose |
| **Gradient Boosting** | Ensemble | High accuracy |
| **XGBoost** | Gradient Boosting | Large datasets |
| **LightGBM** | Gradient Boosting | Fast training |

## 🌐 API Endpoints Map

### Core Predictions
- `POST /predict` - Generic prediction
- `POST /forecast` - Time series forecasting
- `POST /analyze` - Data analysis
- `POST /investor-risk` - Risk assessment

### AutoML
- `POST /automl/train` - Start training
- `GET /automl/results/{job_id}` - Get results

### Market
- `GET /market/live-data/{symbol}` - Live data
- `POST /market/predict` - Market prediction

### Portfolio
- `POST /portfolio/optimize` - Optimization
- `POST /simulate` - Scenario simulation

### Risk & Anomaly
- `GET /risk/heatmap` - Risk heatmap
- `POST /anomaly/detect` - Anomaly detection

## 🚀 Quick Start Guide

### 1️⃣ Setup Backend
```bash
cd backend
pip install -r requirements.txt
```

Or use the setup script:
```bash
# Windows
setup.bat

# Linux/Mac
chmod +x setup.sh
./setup.sh
```

### 2️⃣ Add Your Dataset
```bash
# Copy your CSV to datasets folder
cp your_data.csv backend/datasets/
```

### 3️⃣ Train Models
```python
# Edit train.py and uncomment:
train_pipeline(
    dataset_name="your_data.csv",
    target_column="revenue"  # Your target
)
```

```bash
python train.py
```

### 4️⃣ Start API Server
```bash
python app.py
```

Visit: http://localhost:8000/docs

### 5️⃣ Connect Frontend
```bash
# Start React app (in separate terminal)
cd ..
npm run dev
```

## 📁 File Purposes

| File | Purpose |
|------|---------|
| `app.py` | FastAPI server with all endpoints |
| `train.py` | Trains and saves ML models |
| `requirements.txt` | Python package dependencies |
| `datasets/` | Store your training data here |
| `models/` | Trained models saved automatically |
| `results/` | Training metrics and logs |
| `.env.example` | Configuration template |

## 🎓 Training Pipeline Flow

```
1. Load Dataset
   └─> Read CSV/Excel from datasets/

2. Preprocess
   └─> Handle missing values
   └─> Encode categorical features
   └─> Scale numerical features

3. Train Multiple Models
   └─> Linear Regression
   └─> Random Forest
   └─> XGBoost
   └─> LightGBM
   └─> Gradient Boosting

4. Evaluate & Compare
   └─> Calculate MAE, RMSE, R²
   └─> Select best performer

5. Save Best Model
   └─> Save to models/ as .pkl file
   └─> Save metadata to results/
```

## 🔌 Frontend-Backend Integration

### Frontend API Call Example:
```javascript
import axios from 'axios';

const response = await axios.post('http://localhost:8000/predict', {
  data: { revenue: 100000, market_cap: 5000000 },
  model_type: "xgboost"
});

console.log(response.data.prediction); // 125000.50
```

### Backend Serves Prediction:
```python
@app.post("/predict")
async def predict(request: PredictionRequest):
    # Load trained model
    model = load_model("xgboost_latest.pkl")
    
    # Make prediction
    prediction = model.predict(request.data)
    
    return {"prediction": prediction}
```

## 🎯 Next Steps

- [ ] Add your datasets to `backend/datasets/`
- [ ] Train models with `python train.py`
- [ ] Start API with `python app.py`
- [ ] Test endpoints at http://localhost:8000/docs
- [ ] Connect React frontend to backend API
- [ ] Deploy to production (Heroku, AWS, GCP)

## 📚 Resources

- **FastAPI Docs**: https://fastapi.tiangolo.com/
- **scikit-learn**: https://scikit-learn.org/
- **XGBoost**: https://xgboost.readthedocs.io/
- **React**: https://react.dev/

---

**Built with ❤️ for Freeport AI Platform**
