# 🏠 California House Price Prediction using Linear Regression

## 📌 Project Overview

This project builds a Machine Learning model to predict California house prices using the California Housing Dataset from Scikit-learn.

The project demonstrates the complete Machine Learning workflow, including:

- Data Loading
- Exploratory Data Analysis (EDA)
- Data Visualization
- Data Preprocessing
- Train-Test Split
- Linear Regression Model
- Model Evaluation
- Model Saving

This project was developed as part of an Artificial Intelligence & Machine Learning Internship Task.

---

## 🎯 Objective

To build and evaluate a Linear Regression model that predicts house prices based on housing characteristics such as median income, house age, average rooms, population, latitude, and longitude.

---

## 📊 Dataset

**Dataset:** California Housing Dataset

Source:
https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset

Number of Samples: **20,640**

Number of Features: **8**

Target Variable:
- HousePrice

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

---

## 📂 Project Structure

```text
ML_Task_1/
│
├── task1_ml_linear_regression.ipynb
├── house_price_model.pkl
├── README.md
├── requirements.txt
├── report.pdf
└── images/
```

---

## 🚀 Machine Learning Workflow

1. Import Libraries
2. Load Dataset
3. Exploratory Data Analysis
4. Data Visualization
5. Train-Test Split
6. Train Linear Regression Model
7. Make Predictions
8. Evaluate Model
9. Save Model

---

## 📈 Evaluation Metrics

The model was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

These metrics help measure prediction accuracy and model performance.

---

## 📷 Visualizations

The notebook includes:

- Histograms
- Correlation Heatmap
- Scatter Plot
- Box Plot
- Actual vs Predicted Plot

---

## 💾 Saved Model

The trained model is saved using Joblib:

```python
joblib.dump(model, "house_price_model.pkl")
```

---

## ▶️ How to Run the Project

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/california-house-price-prediction.git
```

Move into the project folder

```bash
cd california-house-price-prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

---

## 📌 Future Improvements

- Feature Engineering
- Hyperparameter Tuning
- Compare Multiple Regression Models
- Deploy using Streamlit

---

## 👨‍💻 Author

**Souparno Podder**

Artificial Intelligence & Machine Learning Enthusiast

GitHub:
https://github.com/souparnopodder2004-lgtm

LinkedIn:
(Add your LinkedIn profile link here)

---

## ⭐ Acknowledgements

- Scikit-learn
- California Housing Dataset
- MainCrafts AI & ML Internship
