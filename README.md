# 🫀 Cardiovascular Disease Prediction System

A full-stack machine learning application for predicting cardiovascular disease risk based on patient health metrics. Built with FastAPI, React, and XGBoost.

## 📋 Overview

## Website Link : [https://cvd-app.netlify.app/]

This application uses machine learning to assess cardiovascular disease risk by analyzing patient health data including age, gender, blood pressure, cholesterol levels, and lifestyle factors. The model provides risk predictions to help with early detection and prevention.

## ✨ Features

- **Real-time Predictions**: Instant cardiovascular disease risk assessment
- **Interactive UI**: User-friendly form with input validation
- **RESTful API**: FastAPI backend with automatic documentation
- **Machine Learning**: XGBoost model trained on cardiovascular health data
- **BMI Calculation**: Automatic BMI computation from height and weight
- **Docker Support**: Fully containerized for easy deployment
- **Responsive Design**: Modern UI built with React, TypeScript, and Shadcn/ui
- **Data Analysis**: Jupyter notebooks for EDA and model training

## 🛠️ Tech Stack

### Backend
- **FastAPI** - High-performance web framework
- **XGBoost** - Gradient boosting machine learning model
- **Pandas** - Data manipulation and analysis
- **Scikit-learn** - Model evaluation and preprocessing
- **Pydantic** - Data validation and settings management
- **Uvicorn** - ASGI server

### Frontend
- **React** - UI library
- **TypeScript** - Type-safe JavaScript
- **Vite** - Build tool and dev server
- **Shadcn/ui** - UI components (Radix UI + Tailwind CSS)
- **React Hook Form** - Form state management
- **Lucide React** - Icon library

### DevOps
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration

## 📁 Project Structure

```
cvd/
├── backend/
│   ├── app.py              # FastAPI application
│   ├── xgb_grid.pkl        # Trained XGBoost model
│   ├── requirements.txt    # Python dependencies
│   └── Dockerfile          # Backend container config
├── frontend/
│   ├── src/
│   │   ├── App.tsx         # Main React component
│   │   ├── components/     # Reusable UI components
│   │   └── styles/         # CSS styles
│   ├── package.json        # Node dependencies
│   ├── vite.config.ts      # Vite configuration
│   └── Dockerfile          # Frontend container config
├── cardio_train.csv        # Training dataset
├── EDA.ipynb               # Exploratory Data Analysis
├── Modelling.ipynb         # Model training and evaluation
└── docker-compose.yml      # Container orchestration
```

### Web Interface

1. Navigate to the application URL
2. Fill in the patient information:
   - **Age**: Patient's age in years (1-99)
   - **Gender**: Male or Female
   - **Height**: Height in centimeters (1-250 cm)
   - **Weight**: Weight in kilograms (1-150 kg)
   - **Systolic BP**: Upper blood pressure reading (1-250 mmHg)
   - **Diastolic BP**: Lower blood pressure reading (1-150 mmHg)
   - **Cholesterol**: Cholesterol level (100-259 mg/dL)
   - **Glucose**: Blood glucose level (50-149 mg/dL)
   - **Smoking**: Yes/No
   - **Alcohol**: Yes/No
   - **Physical Activity**: Yes/No
3. Click "Predict Risk"
4. View the cardiovascular disease risk assessment

### API Usage

**Endpoint**: `POST /predict`

**Request Body**:
```json
{
  "age": 55,
  "gender": "male",
  "height": 175,
  "weight": 80,
  "ap_hi": 130,
  "ap_lo": 85,
  "cholesterol": 200,
  "gluc": 100,
  "smoke": "no",
  "alco": "no",
  "active": "yes"
}
```

**Response**:
```json
{
  "prediction": 0,
  "risk": "Low Risk"
}
```

**cURL Example**:
```bash
curl -X POST "http://localhost:8000/predict" \
  -H "Content-Type: application/json" \
  -d '{
    "age": 55,
    "gender": "male",
    "height": 175,
    "weight": 80,
    "ap_hi": 130,
    "ap_lo": 85,
    "cholesterol": 200,
    "gluc": 100,
    "smoke": "no",
    "alco": "no",
    "active": "yes"
  }'
```

## 🤖 Model Information

### Features Used
- **Demographics**: Age, Gender
- **Physical Metrics**: Height, Weight, BMI (calculated)
- **Vital Signs**: Systolic BP, Diastolic BP
- **Lab Values**: Cholesterol, Glucose
- **Lifestyle**: Smoking, Alcohol consumption, Physical activity

### Model Pipeline
1. **Data Preprocessing**: Feature engineering and encoding
2. **Algorithm**: XGBoost Classifier
3. **Hyperparameter Tuning**: Grid search optimization
4. **Validation**: Cross-validation and test set evaluation

### Notebooks
- **EDA.ipynb**: Exploratory data analysis and visualization
- **Modelling.ipynb**: Model training, evaluation, and selection


## 📊 Dataset

The model is trained on the Cardiovascular Disease dataset containing patient records with various health metrics and cardiovascular disease diagnoses.

**Source**: `cardio_train.csv`



