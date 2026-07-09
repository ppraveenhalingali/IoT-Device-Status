# IoT Device Status Prediction using Machine Learning

## 📌 Project Overview

This project predicts the operational status of IoT devices using Machine Learning. Sensor readings such as temperature, humidity, vibration, battery voltage, signal strength, CPU usage, and memory usage are analyzed to classify the device into one of three categories:

- Normal
- Warning
- Critical

The project demonstrates the complete Machine Learning pipeline, including data preprocessing, feature engineering, model training, evaluation, and prediction.

---

## 🎯 Objectives

- Predict the health status of IoT devices.
- Detect abnormal device behavior at an early stage.
- Reduce maintenance costs through predictive analytics.
- Demonstrate an end-to-end Machine Learning workflow.

---

## 📂 Dataset

The dataset contains **1000 records** with **15 attributes**.

### Features

| Feature | Description |
|----------|-------------|
| Timestamp | Date and time of sensor reading |
| Device_ID | Unique device identifier |
| Device_Type | Type of IoT device |
| Location | Device installation location |
| Connection_Type | Communication technology |
| Temperature_C | Temperature (°C) |
| Humidity_% | Humidity (%) |
| Vibration_g | Device vibration |
| Power_W | Power consumption |
| Battery_Voltage | Battery voltage |
| Signal_Strength_dBm | Wireless signal strength |
| Packet_Loss_% | Network packet loss |
| CPU_Usage_% | CPU utilization |
| Memory_Usage_% | Memory utilization |
| Device_Status | Target variable |

Target Classes:

- Normal
- Warning
- Critical

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Machine Learning Workflow

1. Import Libraries
2. Load Dataset
3. Exploratory Data Analysis (EDA)
4. Data Cleaning
5. Missing Value Handling
6. Duplicate Removal
7. Feature Engineering
8. One-Hot Encoding
9. Label Encoding
10. Feature Selection
11. Train-Test Split
12. Model Training
13. Prediction
14. Model Evaluation
15. Feature Importance
16. New Data Prediction

---

## 🤖 Machine Learning Algorithm

**Random Forest Classifier**

Random Forest is an ensemble learning algorithm that combines multiple Decision Trees to improve prediction accuracy and reduce overfitting.

---

## 📈 Model Evaluation

The model is evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score

---

## 📁 Project Structure

```
IoT_Device_Status_Prediction/
│
├── dataset/
│   └── IoT_Device_Status_ML_Dataset.csv
│
├── notebooks/
│   └── IoT_Device_Status_Prediction.ipynb
│
├── images/
│
├── README.md
│
└── requirements.txt
```

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/IoT-Device-Status-Prediction.git
```

Navigate to the project

```bash
cd IoT-Device-Status-Prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook

```bash
jupyter notebook
```

---

## ▶️ How to Run

1. Open the notebook.
2. Run all cells sequentially.
3. Train the Random Forest model.
4. Evaluate the model.
5. Predict the status of new IoT devices.

---

## 📷 Sample Prediction

Input Sensor Values

```
Temperature : 45°C
Humidity : 65%
Vibration : 2.5 g
Power : 180 W
Battery Voltage : 3.8 V
Signal Strength : -60 dBm
Packet Loss : 2%
CPU Usage : 35%
Memory Usage : 40%
```

Predicted Status

```
Normal
```

---

## 📌 Future Improvements

- Deploy using Flask or Streamlit
- Hyperparameter tuning
- Model optimization
- Real-time IoT data integration
- Cloud deployment
- Live monitoring dashboard

---

## 👨‍💻 Author

**Praveen H**

Electronics and Communication Engineering

Machine Learning | Data Science | Embedded Systems | IoT

---

## ⭐ If you found this project useful, consider giving it a star.
