# 🌍 AQI Prediction App

**Author**: Vedant

A machine learning-powered web application that predicts the **Air Quality Index (AQI)** of Indian cities based on pollutant concentrations. Built with **Streamlit** for the frontend and a **RandomForestRegressor** model trained on real-world air quality data.

---

## ✨ Features

- **Real-time AQI Prediction** — Enter pollutant values and get an instant AQI prediction.
- **Automatic Unit Conversion** — User inputs are in **ppb** and are automatically converted to the units required by the model:

  | Pollutant | Conversion Factor | Output Unit |
  |-----------|-------------------|-------------|
  | NO₂ | × 1.88 | µg/m³ |
  | SO₂ | × 2.62 | µg/m³ |
  | O₃ | × 1.96 | µg/m³ |
  | CO | × 0.00115 | mg/m³ |

- **Color-coded AQI Display** — The predicted AQI is displayed with a color corresponding to its severity level (Good → Hazardous).
- **City Selection** — Choose from a list of Indian cities for city-specific predictions.
- **Interactive Visualizations** — Browse project-related data visualizations within the app.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

1. **Clone the repository**:
   ```bash
   git clone <your-repo-url>
   cd "AQI-Predictor"
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**:
   ```bash
   cd frontend
   streamlit run main.py
   ```

---

## 📁 Project Structure

```
AQI-Predictor/
├── frontend/
│   ├── main.py              # Streamlit app (UI + prediction logic)
│   ├── images/              # Visualizations displayed in the app
│   └── objects/             # Serialized ML objects
│       ├── model_no_3.pkl   # Trained RandomForestRegressor model
│       ├── scaler.pkl       # Feature scaler
│       ├── encoder.pkl      # City label encoder
│       ├── feature_cols.pkl # Feature column names
│       └── city_list.pkl    # List of supported cities
├── notebook/                # Jupyter Notebooks for model development
├── requirements.txt         # Python dependencies
├── .gitignore
└── README.md
```

---

## � Dataset

- **Source**: [Air Quality Data in India (2015–2024)]https://www.kaggle.com/datasets/ankushpanday1/air-quality-data-in-india-2015-2024
- **Input Features**: `PM2.5`, `PM10`, `NO₂`, `CO`, `SO₂`, `O₃`, `City`
- **Target**: `AQI`

---

## 🧠 Model Details

- **Algorithm**: RandomForestRegressor
- **Preprocessing**: Feature scaling via StandardScaler, city encoding via LabelEncoder, weekly rolling averages
- **Performance**:

  | Metric   | Score   |
  |----------|---------|
  | R² Score | 0.9490  |
  | MSE      | 591.35  |

---

## 🛠️ Tech Stack

| Component  | Technology        |
|------------|-------------------|
| Frontend   | Streamlit         |
| ML Model   | Scikit-learn      |
| Data       | Pandas, NumPy     |
| Language   | Python            |

---

## 🎨 AQI Color Scale

| AQI Range | Category       | Color   |
|-----------|----------------|---------|
| 0–50      | Good           | 🟢 Green  |
| 51–100    | Satisfactory   | 🟡 Yellow |
| 101–150   | Moderate       | 🟠 Orange |
| 151–200   | Poor           | 🔴 Red    |
| 201–300   | Very Poor      | 🟤 Brown  |
| 301+      | Severe         | ⚫ Dark   |

---

## � Key Takeaways

- The **RandomForestRegressor** model provides highly accurate AQI predictions with an R² score of **0.9490**.
- Thoughtful data preprocessing — including outlier handling, imputation, and rolling averages — significantly improved model performance.
- Streamlit enables an accessible, interactive interface for real-time AQI prediction.

---

## 📄 License

This project is for educational purposes.
