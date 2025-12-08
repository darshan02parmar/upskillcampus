# Machine Learning Projects 

**Author:** Darshan Parmar  
**Organization:** Upskill Campus (USC) & The IoT Academy in collaboration with UniConverge Technologies Pvt Ltd (UCT)

## 📋 Overview

This repository contains two end-to-end machine learning projects completed during a 4-week Industrial Internship. Both projects follow the CRISP-DM methodology and demonstrate practical solutions to real-world industry problems.

### Projects Included:
1. **Smart City Traffic Forecasting** - Predicting hourly traffic volume at multiple city junctions
2. **Quality Prediction in Mining Process** - Predicting % Silica Concentrate using sensor data

---

## 🚦 Project 1: Smart City Traffic Forecasting

### Problem Statement
Urban traffic congestion is a major challenge. This project forecasts hourly vehicle count at various city junctions using historical sensor data. Accurate forecasting supports traffic control, road planning, and resource management.

### Dataset
- **Training Data:** `train_aWnotuB.csv` (48,120 rows)
- **Test Data:** `test_BdBKkAj.csv` (11,808 rows)
- **Features:** DateTime, Junction, Vehicles
- **Date Range:** 2015-11-01 to 2017-10-31

### Key Features
- Time-series feature engineering (hour, day, month, weekend flags)
- Lag features (1-hour, 2-hour, 3-hour previous values)
- Random Forest Regressor for non-linear pattern capture
- Temporal pattern recognition (morning/evening peaks)

### Results
- Model successfully captures temporal patterns
- Improved RMSE compared to baseline models
- Identified traffic peaks at morning (8-10 AM) and evening (5-7 PM) hours

---

## ⛏️ Project 2: Quality Prediction in Mining Process

### Problem Statement
In mining operations, the % Silica Concentrate determines ore quality. Lab testing is slow and expensive. This project predicts % Silica in real-time using sensor data (air flow, level, density, pH, etc.) to improve process efficiency and reduce wastage.

### Dataset
- **Dataset:** `MiningProcess_Flotation_Plant_Database.csv` (737,453 rows, 24 columns)
- **Target Variable:** % Silica Concentrate
- **Features:** 22 sensor features including:
  - Iron/Silica Feed percentages
  - Starch Flow, Amina Flow
  - Ore Pulp Flow, pH, Density
  - Flotation Column Air Flow (7 columns)
  - Flotation Column Level (7 columns)
- **Date Range:** 2017-03-10 onwards (hourly data)

### Key Features
- Time-series interpolation for handling missing values
- Feature importance analysis
- Baseline comparison (Linear Regression vs Random Forest)
- Random Forest Regressor with optimized hyperparameters

### Results
- Random Forest significantly outperformed Linear Regression
- Top predictors identified: Air Flow sensors, Level measurements, Density
- Model helps operators adjust parameters earlier to improve quality

---

## 🛠️ Technologies & Libraries

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Scikit-learn** - Machine learning models
  - `RandomForestRegressor`
  - `LinearRegression`
- **Matplotlib & Seaborn** - Data visualization
- **Jupyter Notebook** - Interactive development environment

---

## 📁 Project Structure

```
Project1/
│
├── ML_Project_Darshan_Parmar_USC.ipynb.ipynb  # Main notebook with both projects
│
├── Data Files/
│   ├── train_aWnotuB.csv                      # Project 1 training data
│   ├── test_BdBKkAj.csv                       # Project 1 test data
│   ├── MiningProcess_Flotation_Plant_Database.csv  # Project 2 dataset
│   └── Final_Submission_Traffic.csv           # Project 1 predictions
│
├── Visualizations/
│   ├── Week1_Average_Vehicles_by_Hour.png     # Traffic patterns
│   ├── Week1_Traffic_by_Junction.png          # Junction analysis
│   ├── Week1_Target_Trend.png                 # Mining target variable
│   ├── Week4_Feature_Importance.png           # Feature importance
│   └── Week4_Actual_vs_Predicted.png          # Model performance
│
├── Documentation/
│   ├── Project1_Quality Prediction in a Mining Process.docx
│   └── Sample_InternshipReport_USC_UCT.docx
│
└── README.md                                   # This file
```

---

## 🚀 Installation & Setup

### Prerequisites
- Python 3.7 or higher
- pip (Python package installer)

### Step 1: Clone the Repository
```bash
git clone <repository-url>
cd Project10
```

### Step 2: Install Required Packages
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

Or use the requirements file (if available):
```bash
pip install -r requirements.txt
```

### Step 3: Launch Jupyter Notebook
```bash
jupyter notebook
```

Then open `ML_Project_Darshan_Parmar_USC.ipynb.ipynb`

---

## 📖 Usage

### Running Project 1 (Traffic Forecasting)
1. Ensure `train_aWnotuB.csv` and `test_BdBKkAj.csv` are in the project directory
2. Open the notebook and navigate to **PROJECT 1** section
3. Run cells sequentially from Week 1 to Week 4
4. Model will generate predictions and visualizations

### Running Project 2 (Mining Quality Prediction)
1. Ensure `MiningProcess_Flotation_Plant_Database.csv` is in the project directory
2. Open the notebook and navigate to **PROJECT 2** section
3. Run cells sequentially from Week 1 to Week 4
4. Model will generate feature importance plots and performance metrics

---

## 📈 Key Results

### Project 1: Traffic Forecasting
- Successfully captured temporal patterns
- Lag features improved prediction accuracy
-  Identified peak traffic hours and junction differences

### Project 2: Mining Quality Prediction
- Random Forest outperformed Linear Regression
- Identified critical sensors (Air Flow, Level, Density)
-  Time-series interpolation preserved temporal patterns
-  Model enables proactive quality control

---

## 👤 Author

**Darshan Parmar**

Industrial Internship Program:  
- **Organized by:** Upskill Campus (USC) & The IoT Academy  
- **In collaboration with:** UniConverge Technologies Pvt Ltd (UCT)

---

## 📄 License

This project is part of an educational internship program. Please refer to the dataset sources for usage terms.

---


