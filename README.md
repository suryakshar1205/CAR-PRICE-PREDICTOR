
# 🚗 Car Price Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-yellow)
![Regression](https://img.shields.io/badge/Type-Regression-green)
![License](https://img.shields.io/badge/License-MIT-brightgreen)

A machine learning project that predicts the **selling price of used cars** based on features such as car age, fuel type, transmission type, kilometers driven, and showroom price.

The model learns patterns from historical car data and estimates the **market value of a car**.

---

# 📌 Project Overview

Used car pricing depends on many factors including:

* vehicle age
* fuel type
* transmission type
* number of kilometers driven
* showroom price

This project builds a **machine learning regression model** that predicts the **estimated selling price** of a car using these features.

Example:

```text
Car: Hyundai i20
Year: 2018
Fuel: Petrol
Transmission: Manual
Driven: 40,000 km
```

Predicted Output:

```text
Estimated Price: ₹5.3 lakh
```

---

# 🏗 Project Workflow

```text
Dataset
   │
   ▼
Data Preprocessing
   │
   ▼
Feature Engineering
   │
   ▼
Categorical Encoding
   │
   ▼
Train-Test Split
   │
   ▼
Regression Model Training
   │
   ▼
Model Evaluation
   │
   ▼
Price Prediction
```

---

# 📊 Dataset

The dataset contains information about **used cars and their selling prices**.

### Dataset Features

| Feature       | Description               |
| ------------- | ------------------------- |
| Car_Name      | Name of the car           |
| Year          | Year of manufacture       |
| Selling_Price | Selling price of the car  |
| Present_Price | Current showroom price    |
| Driven_kms    | Kilometers driven         |
| Fuel_Type     | Petrol / Diesel / CNG     |
| Selling_type  | Dealer / Individual       |
| Transmission  | Manual / Automatic        |
| Owner         | Number of previous owners |

### Example Dataset Entry

| Car_Name    | Year | Present_Price | Driven_kms | Fuel_Type | Transmission | Owner |
| ----------- | ---- | ------------- | ---------- | --------- | ------------ | ----- |
| Hyundai i20 | 2018 | 7.2           | 40000      | Petrol    | Manual       | 0     |

---

# ⚙️ Technologies Used

| Technology       | Purpose                     |
| ---------------- | --------------------------- |
| Python           | Programming language        |
| Pandas           | Data processing             |
| NumPy            | Numerical computations      |
| Matplotlib       | Data visualization          |
| Scikit-Learn     | Machine learning algorithms |
| Jupyter Notebook | Model development           |

---

# 📂 Project Structure

```text
CAR-PRICE-PREDICTOR
│
├── Car_Price_Predictor.ipynb
├── car data.csv
└── README.md
```

---

# 🔬 Implementation

## 1️⃣ Import Libraries

The required libraries for machine learning and data analysis are imported.

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

---

# 2️⃣ Data Loading

The dataset is loaded using Pandas.

```python
car_data = pd.read_csv('car data.csv')
```

This creates a **DataFrame containing car records**.

---

# 3️⃣ Data Preprocessing

Data preprocessing includes:

* checking missing values
* analyzing feature distributions
* removing unnecessary columns

---

# 4️⃣ Feature Engineering

A new feature is created:

```python
Car_Age = Current Year - Year
```

Car age helps the model understand **depreciation of vehicle value**.

---

# 5️⃣ Encoding Categorical Variables

Categorical features are converted into numeric values.

Example:

| Feature      | Encoding              |
| ------------ | --------------------- |
| Fuel_Type    | Petrol / Diesel / CNG |
| Transmission | Manual / Automatic    |
| Selling_type | Dealer / Individual   |

This allows machine learning models to process the data.

---

# 6️⃣ Train-Test Split

The dataset is divided into training and testing sets.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
X, Y, test_size=0.2
)
```

| Dataset       | Portion |
| ------------- | ------- |
| Training Data | 80%     |
| Testing Data  | 20%     |

---

# 🤖 Machine Learning Model

The project uses **Regression algorithms** to estimate the selling price.

### Linear Regression

Linear regression models the relationship between features and price:

[
Price = w_1x_1 + w_2x_2 + ... + b
]

Where:

* (x) = car features
* (w) = model weights
* (b) = bias

The model learns these parameters from the training data.

---

# 📊 Model Evaluation

The model performance is evaluated using regression metrics.

| Metric              | Description                                       |
| ------------------- | ------------------------------------------------- |
| R² Score            | Measures how well predictions match actual values |
| Mean Absolute Error | Average prediction error                          |
| Mean Squared Error  | Squared error penalty                             |

Example:

```python
model.score(X_test, y_test)
```

Higher score indicates **better prediction accuracy**.

---

# 🔮 Example Prediction

Example car input:

```text
Car Age: 5
Present Price: 8 lakh
Driven: 40,000 km
Fuel Type: Petrol
Transmission: Manual
```

Predicted Output:

```text
Estimated Selling Price: ₹5.4 lakh
```

---

# 📈 Applications

This model can be used for:

* Used car marketplaces
* Car resale value estimation
* Automotive analytics
* Online car pricing tools

---

# 📚 Learning Outcomes

Through this project:

* Implemented a **machine learning regression pipeline**
* Performed **data preprocessing and feature engineering**
* Encoded categorical variables
* Built a **price prediction model**
* Evaluated model performance using regression metrics

---

# 🔮 Future Improvements

Possible improvements:

* Use advanced models like **Random Forest Regression**
* Apply **XGBoost for better accuracy**
* Deploy the model using **Flask or Streamlit**
* Build a **web interface for car price prediction**

---

# 🤝 Contributing

Contributions are welcome.

Steps:

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Submit a pull request

---

If you want, I can also show you **how to organize these projects so your GitHub profile looks like a strong Machine Learning portfolio for internships and recruiters.**
