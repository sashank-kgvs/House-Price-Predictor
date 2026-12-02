# 🏠 House Price Prediction Using Linear Regression

## 📌 Project Overview

This project focuses on predicting median house values using **Machine Learning and Linear Regression**.

The model is trained using the California Housing Dataset and uses various housing-related features to estimate median house prices.

The project demonstrates the complete Machine Learning workflow, including data exploration, preprocessing, model training, evaluation, visualization, and model saving.

## 🎯 Project Objectives

- Understand and explore a real-world housing dataset.
- Perform Exploratory Data Analysis (EDA).
- Build a Linear Regression model.
- Evaluate model performance using appropriate metrics.
- Visualize actual and predicted house prices.
- Save and reload the trained model using Joblib.

## 📊 Dataset Information

**Dataset:** California Housing Dataset

The dataset contains 20,640 observations and 8 input features.

### Input Features

| Feature | Description |
|---|---|
| MedInc | Median income |
| HouseAge | Median house age |
| AveRooms | Average number of rooms |
| AveBedrms | Average number of bedrooms |
| Population | Population |
| AveOccup | Average household occupancy |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |

**Target Variable:** `MedHouseVal`

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Load the California Housing Dataset.
3. Perform Exploratory Data Analysis.
4. Analyze feature distributions and correlations.
5. Separate input features and target variable.
6. Split the dataset into training and testing sets.
7. Train the Linear Regression model.
8. Predict house values using the trained model.
9. Evaluate model performance.
10. Visualize predictions and residuals.
11. Save and reload the trained model using Joblib.

## 📈 Model Evaluation

The Linear Regression model was evaluated using three performance metrics.

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 0.533 |
| Root Mean Squared Error (RMSE) | 0.746 |
| R² Score | 0.576 |

The model explains approximately **57.6% of the variation** in median house values.

## 📉 Visualizations

### Actual vs Predicted Values

This plot compares actual house values with the values predicted by the Linear Regression model.

![Actual vs Predicted](plots/actual_vs_predicted.png)

### Residual Plot

This plot illustrates the prediction errors and helps understand the model's performance.

![Residual Plot](plots/residual_plot.png)

## 📁 Project Structure

```text
House-Price-Predictor/
│
├── task1_ml_linear_regression.ipynb
├── README.md
├── house_price_report.pdf
│
├── model/
│   └── linear_regression_model.pkl
│
└── plots/
    ├── actual_vs_predicted.png
    └── residual_plot.png
```

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/House-Price-Predictor.git
```

### 2. Navigate to the Project Folder

```bash
cd House-Price-Predictor
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn joblib notebook
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `task1_ml_linear_regression.ipynb` and execute the notebook cells.

## 🔮 Future Improvements

- Experiment with advanced regression algorithms.
- Improve prediction accuracy through feature engineering.
- Perform hyperparameter tuning.
- Develop a simple web application for house price prediction.

## 👨‍💻 Project Information

**Project:** House Price Prediction Using Linear Regression  
**Domain:** Machine Learning  
**Dataset:** California Housing Dataset  
**Model:** Linear Regression

---

⭐ If you find this project useful, feel free to explore the repository!
