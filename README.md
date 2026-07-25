# 📡 IoT Device Status Prediction using Machine Learning

An intelligent Machine Learning project that predicts the operational status of IoT devices using sensor data. The model analyzes various device parameters such as temperature, humidity, battery voltage, signal strength, CPU usage, memory usage, and packet loss to classify the device health into different operating states.

---

## 📖 Project Overview

IoT devices continuously generate sensor data that can be analyzed to detect abnormal behavior and predict device status before failures occur.

This project applies Machine Learning techniques to classify the operational state of IoT devices based on real-world sensor readings. The workflow includes data preprocessing, exploratory data analysis (EDA), model training, evaluation, and saving the trained model for future predictions.

---

## 🎯 Objectives

- Predict IoT device operational status
- Detect abnormal device behavior
- Improve reliability of IoT systems
- Perform Exploratory Data Analysis (EDA)
- Train and evaluate Machine Learning models

---

# ✨ Features

- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Machine Learning Model Training
- Model Evaluation
- Device Status Prediction
- Saved Trained Model (.pkl)

---

# 🛠 Technologies Used

| Category | Technology |
|-----------|------------|
| Language | Python |
| Notebook | Jupyter Notebook |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Storage | Pickle (.pkl) |

---

# 📂 Repository Structure

```
IoT-Device-Status-Prediction-using-Machine-Learning/

│── Data Analysis (EDA)/
│
│── IoT_Device_Status_RF.ipynb
│
│── IoT_trained.pkl
│
└── README.md
```

---

# 📊 Dataset Features

The model uses sensor readings collected from IoT devices.

Example features include:

- Temperature
- Humidity
- Battery Voltage
- Signal Strength
- CPU Usage
- Memory Usage
- Packet Loss
- Device Status (Target Variable)

---

# ⚙ Machine Learning Workflow

```
        Dataset
            │
            ▼
    Data Preprocessing
            │
            ▼
 Missing Value Handling
            │
            ▼
 Exploratory Data Analysis
            │
            ▼
 Feature Selection
            │
            ▼
 Train/Test Split
            │
            ▼
 Random Forest Model
            │
            ▼
 Model Evaluation
            │
            ▼
 Save Trained Model
            │
            ▼
 Device Status Prediction
```

---

# 📈 Exploratory Data Analysis (EDA)

The project includes comprehensive EDA to understand the dataset.

Performed analysis includes:

- Missing Value Analysis
- Feature Distribution
- Correlation Matrix
- Class Distribution
- Histograms
- Box Plots
- Heatmaps

---

# 🤖 Machine Learning Model

Model Used

- Random Forest Classifier

The model is trained to classify the operational status of IoT devices using multiple sensor parameters.

The trained model is saved as:

```
IoT_trained.pkl
```

for future predictions.

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/ppraveenhalingali/IoT-Device-Status-Prediction-using-Machine-Learning.git
```

Move into the project

```bash
cd IoT-Device-Status-Prediction-using-Machine-Learning
```

Install dependencies

```bash
pip install pandas
pip install numpy
pip install matplotlib
pip install seaborn
pip install scikit-learn
pip install jupyter
```

---

# ▶️ Usage

Open the notebook

```bash
jupyter notebook
```

Run

```
IoT_Device_Status_RF.ipynb
```

The notebook performs:

- Data Loading
- Data Cleaning
- Feature Engineering
- EDA
- Model Training
- Evaluation
- Prediction
- Model Saving

---

# 📊 Expected Output

The model predicts the operational status of IoT devices based on sensor readings.

Possible predictions include:

- Normal
- Warning
- Critical
- Fault

*(Update these labels if your dataset uses different classes.)*

---

# 🌍 Applications

- Smart Manufacturing
- Industrial IoT
- Predictive Maintenance
- Smart Agriculture
- Smart Healthcare
- Smart Cities
- Remote Device Monitoring

---

# 🔮 Future Enhancements

- Real-Time Prediction Dashboard
- IoT Sensor Integration
- MQTT Communication
- Cloud Deployment
- Flask Web Application
- Streamlit Dashboard
- Deep Learning Models
- Live Device Monitoring

---

# 👨‍💻 Author

**Praveen H**

Electronics and Communication Engineering

### Areas of Interest

- Embedded Systems
- IoT
- Machine Learning
- Artificial Intelligence
- Python
- Data Science

GitHub:
https://github.com/ppraveenhalingali

LinkedIn:
(Add your LinkedIn Profile)

---

# ⭐ Support

If you found this project useful, please consider giving it a ⭐ Star.

---

# 📜 License

This project is intended for educational and learning purposes.
