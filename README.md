# Water Quality Prediction Using Machine Learning

A Django web application that predicts water potability using multiple machine learning classification algorithms based on 9 physicochemical water quality parameters.

## 🧪 What It Does

Users can input water quality parameters (pH, Hardness, Solids, Chloramines, Sulfate, Conductivity, Organic Carbon, Trihalomethanes, Turbidity) and the system predicts whether the water is potable or not. The app also benchmarks four ML classifiers against each other with full evaluation metrics.

## 🤖 ML Models

| Model | What It Does |
|-------|--------------|
| Decision Tree | Tree-based classifier |
| K-Nearest Neighbors | Distance-based classifier |
| Random Forest | Ensemble tree classifier |
| Gradient Boosting | Sequential ensemble classifier |

Each model is evaluated on accuracy, precision, recall, and F1-score.

## 🛠️ Tech Stack

- **Backend:** Django 4.0
- **ML:** scikit-learn, TensorFlow/Keras, XGBoost
- **Data:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Frontend:** Django Templates, Bootstrap

## 🚀 Quick Start

```bash
# 1. Clone and enter the project
cd Water_Quality

# 2. Create a virtual environment
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # macOS/Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run migrations
python manage.py migrate

# 5. Start the server
python manage.py runserver
```

Open http://127.0.0.1:8000 in your browser.

## 🔑 Default Credentials

| Role | Username | Password |
|------|----------|----------|
| Admin | admin | admin |

## 📁 Project Structure

```
Water_Quality/
├── manage.py
├── requirements.txt
├── Dockerfile
├── db.sqlite3
├── Water_Quality/          # Django project settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── users/                  # User auth app
├── admins/                 # Admin + ML logic app
├── assets/
│   ├── templates/          # HTML templates
│   └── static/             # CSS, JS, images
└── media/                  # Uploaded files
```

## 🐳 Docker

```bash
docker build -t water-quality-prediction .
docker run -p 8000:8000 water-quality-prediction
```

## 📊 Dataset

Uses `water_potability.csv` — contains water quality metrics with a Potability target variable (0 = not potable, 1 = potable).
