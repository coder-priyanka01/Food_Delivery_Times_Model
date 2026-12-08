# 🍔 Food Delivery Time Prediction | Machine Learning

<p align="center">
  **Predicting Delivery Time Using Machine Learning**
</p>

<p align="center">
  <a href="https://food-delivery-times-model.streamlit.app/">
    <img src="https://img.shields.io/badge/Live%20Demo-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live Demo">
  </a>
  <a href="https://github.com/coder-priyanka01/Food_Delivery_Times_Model">
    <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository">
  </a>
</p>

## 🚀 Project Overview

The **Food Delivery Time Prediction System** is a Machine Learning project designed to estimate food delivery time based on important delivery-related factors.

The project uses a Random Forest Regression model to predict the expected delivery duration by analysing distance, weather conditions, traffic levels, time of day, vehicle type, food preparation time, and courier experience.

An interactive Streamlit application allows users to enter delivery details and receive estimated delivery time in minutes.

## ✨ Key Features

- **Delivery Time Prediction:** Estimates delivery duration using a trained Random Forest model.
- **Distance Analysis:** Considers delivery distance in kilometres.
- **Weather Impact:** Supports different weather conditions.
- **Traffic Analysis:** Considers Low, Medium, and High traffic levels.
- **Vehicle Selection:** Supports Bike, Car, and Scooter.
- **Preparation Time:** Includes food preparation duration.
- **Courier Experience:** Considers courier experience in years.
- **Interactive Web App:** Provides real-time predictions through Streamlit.

## 🏗️ Project Workflow

1. **Data Collection:** Load the Food Delivery Times dataset.
2. **Data Preprocessing:** Inspect and handle missing values.
3. **Exploratory Data Analysis:** Explore numerical and categorical delivery-related features.
4. **Feature Encoding:** Convert categorical variables using Label Encoding.
5. **Model Training:** Train regression models to estimate delivery time.
6. **Hyperparameter Tuning:** Optimize Random Forest using RandomizedSearchCV.
7. **Model Evaluation:** Evaluate performance using MAE, MSE, RMSE, and R² Score.
8. **Deployment:** Integrate the saved model into a Streamlit application.

## 📊 Dataset Description

**Dataset:** `Food_Delivery_Times.csv`

**Dataset Size:** 1,000 rows and 9 columns.

| Feature | Description |
|---|---|
| Order_ID | Unique order identifier |
| Distance_km | Delivery distance in kilometres |
| Weather | Weather conditions |
| Traffic_Level | Traffic intensity |
| Time_of_Day | Delivery time period |
| Vehicle_Type | Delivery vehicle |
| Preparation_Time_min | Food preparation time |
| Courier_Experience_yrs | Courier experience |
| Delivery_Time_min | Actual delivery duration (target) |

## 🤖 Machine Learning Model

**Algorithm:** Random Forest Regressor

The notebook explores regression modelling and improves Random Forest performance using `RandomizedSearchCV`.

**Best Hyperparameters:**

- `n_estimators`: 478
- `max_depth`: 21
- `max_features`: 3
- `min_samples_split`: 2
- `min_samples_leaf`: 3

### Model Evaluation Results

| Metric | Optimized Random Forest |
|---|---:|
| MAE | 6.89 |
| MSE | 92.86 |
| RMSE | 9.64 |
| R² Score | 0.79 |

The optimized model achieved an R² score of **0.79** on the notebook's test set.

## 🌐 Streamlit Web Application

**Live Demo:** [Food Delivery Time Prediction App](https://food-delivery-times-model.streamlit.app/)

The application provides an interactive interface where users can enter:

- Delivery Distance (km)
- Preparation Time (minutes)
- Courier Experience (years)
- Weather Conditions
- Traffic Level
- Time of Day
- Vehicle Type

After entering the details and clicking **Predict Delivery Time**, the application displays the estimated delivery duration in minutes.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Algorithm:** Random Forest Regressor
- **Hyperparameter Tuning:** RandomizedSearchCV
- **Feature Encoding:** LabelEncoder
- **Web Framework:** Streamlit
- **Model Storage:** Pickle

## 📂 Project Structure

```text
Food_Delivery_Times_Model/
│
├── Food_Delivery_Times.csv
├── Random_Forest.ipynb
├── main.py
├── random_forest_best_model.pkl
├── label_encoders.pkl
└── requirements.txt
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/coder-priyanka01/Food_Delivery_Times_Model.git
```

### 2. Navigate to the project folder

```bash
cd Food_Delivery_Times_Model
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
streamlit run main.py
```

## 🎯 Project Objective

The objective of this project is to demonstrate how Machine Learning can be applied to real-world food delivery operations by estimating delivery durations using multiple factors and presenting predictions through an interactive web application.

## 👩‍💻 Author

**Priyanka Kumari**

Aspiring Data Analyst | Python Developer | Machine Learning Enthusiast

- **GitHub:** [@coder-priyanka01](https://github.com/coder-priyanka01)
- **Project Repository:** [Food Delivery Time Prediction](https://github.com/coder-priyanka01/Food_Delivery_Times_Model)
- **Live Demo:** [Try the Application](https://food-delivery-times-model.streamlit.app/)

---

⭐ If you find this project interesting, feel free to star the repository.

*Built with Python, Machine Learning & Streamlit.*
