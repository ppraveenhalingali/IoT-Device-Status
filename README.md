# 📡 IoT Device Status Prediction using Machine Learning

> A Machine Learning project that predicts the operational status of IoT devices using sensor data. The project applies data preprocessing, exploratory data analysis (EDA), feature engineering, and a Random Forest Classifier to classify device health based on real-world IoT sensor readings.

---

## 📌 Project Overview

With the rapid growth of the Internet of Things (IoT), monitoring device health has become essential for ensuring reliability and reducing maintenance costs. This project uses Machine Learning to analyze IoT sensor data and predict the operational status of connected devices.

The project includes data preprocessing, exploratory data analysis, feature engineering, model training, evaluation, and model serialization for future predictions.

---

## 🎯 Objectives

- Predict the operational status of IoT devices.
- Analyze sensor data using Exploratory Data Analysis (EDA).
- Train a Machine Learning model for device status classification.
- Improve predictive maintenance using sensor-based analytics.

---

## ✨ Features

- 📊 Exploratory Data Analysis (EDA)
- 🧹 Data Cleaning & Preprocessing
- 🔧 Feature Engineering
- 🤖 Random Forest Classification
- 📈 Model Evaluation
- 💾 Trained Model Export using Pickle
- 📡 IoT Device Status Prediction

---

## 🛠 Technologies Used

| Category | Technology |
|----------|------------|
| Programming Language | Python |
| Notebook | Jupyter Notebook |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Storage | Pickle |

---

## 📂 Repository Structure

```
IoT-Device-Status-Prediction-using-Machine-Learning/
│
├── Data Analysis (EDA)/
├── IoT_Device_Status_ML_Dataset.csv
├── IoT_Device_Status_RF.ipynb
├── IoT_trained.pkl
└── README.md
```

---

## 📊 Dataset

The project uses the dataset:

```
IoT_Device_Status_ML_Dataset.csv
```

### Dataset Features

| Feature | Description |
|----------|-------------|
| Timestamp | Date and time of sensor reading |
| Device_ID | Unique IoT device identifier |
| Device_Type | Type of IoT device |
| Location | Device deployment location |
| Connection_Type | Communication protocol used |
| Temperature_C | Temperature reading (°C) |
| Humidity_% | Humidity (%) |
| Vibration_g | Device vibration |
| Power_W | Power consumption (W) |
| Battery_Voltage | Battery voltage |
| Signal_Strength_dBm | Signal strength |
| Packet_Loss_% | Packet loss (%) |
| CPU_Usage_% | CPU utilization (%) |
| Memory_Usage_% | Memory utilization (%) |
| Device_Status | Target variable |

The dataset contains **500 IoT device records** with both numerical and categorical features used for training and evaluating the Machine Learning model.

---

## ⚙ Machine Learning Workflow

```
Dataset
   │
   ▼
Data Cleaning
   │
   ▼
Feature Engineering
   │
   ▼
Exploratory Data Analysis
   │
   ▼
Train-Test Split
   │
   ▼
Random Forest Classifier
   │
   ▼
Model Evaluation
   │
   ▼
Save Trained Model
```

---

## 🤖 Machine Learning Model

**Algorithm Used**

- Random Forest Classifier

### Why Random Forest?

- High classification accuracy
- Handles both categorical and numerical data
- Robust against overfitting
- Suitable for multi-feature IoT datasets

---

## 📈 Exploratory Data Analysis (EDA)

The project includes:

- Dataset Summary
- Missing Value Analysis
- Feature Distribution
- Correlation Analysis
- Device Status Distribution
- Statistical Analysis
- Data Visualization

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/ppraveenhalingali/IoT-Device-Status-Prediction-using-Machine-Learning.git
```

Navigate to the project directory:

```bash
cd IoT-Device-Status-Prediction-using-Machine-Learning
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

---

## ▶️ Usage

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
IoT_Device_Status_RF.ipynb
```

Run all cells to:

- Load the dataset
- Perform preprocessing
- Conduct EDA
- Train the Random Forest model
- Evaluate model performance
- Save the trained model

---

## 💾 Trained Model

The trained model is stored as:

```
IoT_trained.pkl
```

It can be loaded later for making predictions without retraining.

---

## 🌍 Applications

- Smart Cities
- Industrial IoT
- Predictive Maintenance
- Smart Manufacturing
- Remote Device Monitoring
- Smart Agriculture
- Healthcare Monitoring

---

## 🔮 Future Enhancements

- Real-time IoT sensor integration
- Flask/Streamlit web dashboard
- MQTT support
- Cloud deployment
- Deep Learning models
- Live monitoring and alert system

---

## 👨‍💻 Author

**Praveen H**

Electronics and Communication Engineering

**Areas of Interest**

- Embedded Systems
- Internet of Things (IoT)
- Machine Learning
- Artificial Intelligence
- Python Programming
- Data Analytics

**GitHub**

https://github.com/ppraveenhalingali

---

## ⭐ Support

If you found this project useful, consider giving it a **⭐ Star** on GitHub.

---

## 📜 License

This project is intended for educational and learning purposes.
