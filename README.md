# ❤️ Heart Risk Prediction Web Application

## 📌 Project Overview

The Heart Risk Prediction Web Application is a Machine Learning-based system that predicts the risk level of heart disease (Low, Medium, High) using patient medical data.  
This project integrates a Random Forest classification model with a Flask web application to provide real-time predictions through a user-friendly interface.

The system demonstrates a complete end-to-end machine learning workflow, including data preprocessing, model training, evaluation, and web deployment.

---

## 🎯 Problem Statement

Heart disease is one of the leading causes of death worldwide. Early prediction of heart risk can help in timely medical intervention.  

The goal of this project is to:
- Analyze patient health parameters
- Train a classification model
- Predict heart disease risk category
- Provide results instantly via a web interface

---

## 🛠 Technologies Used

- **Python** – Programming Language
- **Flask** – Web Framework
- **Pandas** – Data Processing
- **Scikit-learn** – Machine Learning Library
- **RandomForestClassifier** – Classification Algorithm
- **HTML** – Frontend Interface

---

## 📂 Dataset Description

The dataset contains medical attributes related to heart health.

### Selected Features Used in Model

- `age`
- `sex`
- `chest pain type`
- `resting bp s`
- `cholesterol`
- `max heart rate`
- `oldpeak`

### Target Variable

- `target` → Represents heart risk category (Low / Medium / High)

---

## 🧠 Machine Learning Workflow

### 1️⃣ Data Loading
The dataset is loaded using Pandas from a CSV file.

### 2️⃣ Feature Selection
Only important medical attributes are selected for model training.

### 3️⃣ Train-Test Split
- 70% data used for training
- 30% data used for testing
- Random state fixed for reproducibility

### 4️⃣ Model Training
A Random Forest Classifier is trained using the training dataset.

### 5️⃣ Model Evaluation
The model performance is evaluated using:
- Accuracy Score
- Confusion Matrix
- Classification Report

---

## 🌐 Web Application Architecture

The project integrates the trained ML model with a Flask web application.

### Application Flow:

1. User enters medical details in the web form.
2. Data is sent to Flask backend via POST request.
3. Input values are converted into numerical format.
4. The trained Random Forest model predicts:
   - Risk Category
   - Probability Scores
5. Results are displayed on the same webpage.

---

## 🔄 Prediction Logic

- User input is collected from `index.html`
- Input is converted to float values
- Data is passed to the trained model
- Model returns:
  - Predicted class
  - Class probability scores

This allows users to understand both the predicted risk and confidence level.

---

## 📊 Model Evaluation Metrics

The following metrics are used to measure model performance:

### ✅ Accuracy Score
Measures overall correctness of predictions.

### 📌 Confusion Matrix
Shows correct and incorrect classifications for each class.

### 📌 Classification Report
Includes:
- Precision
- Recall
- F1-score
- Support

These metrics help evaluate how well the model performs across different risk categories.

---

## 📁 Project Structure

```
Heart-Risk-Prediction/
│
├── app.py                # Flask backend and ML model
├── heart_final.csv       # Dataset
├── templates/
│   └── index.html        # Frontend form
```

---

## 🚀 How to Run the Project

1. Install required dependencies:
   ```
   pip install flask pandas scikit-learn
   ```

2. Run the application:
   ```
   python app.py
   ```

3. Open the browser and visit:
   ```
   http://127.0.0.1:5000/
   ```

---

## 🔐 Key Features of the Project

- End-to-End Machine Learning Implementation
- Random Forest Classification Model
- Real-Time Prediction via Web Interface
- Clean and Simple Frontend
- Model Evaluation Included
- Practical Healthcare Use Case

---

## 📌 Conclusion

This project successfully demonstrates how Machine Learning models can be integrated into web applications for real-world healthcare prediction systems.

It combines:
- Data Analysis
- Model Training
- Performance Evaluation
- Web Deployment using Flask

The Heart Risk Prediction System provides a foundation for developing intelligent healthcare decision-support applications.

---

## 🔮 Future Enhancements

- Deploy the project on cloud (Render / Heroku / AWS)
- Add user authentication
- Improve UI with CSS/Bootstrap
- Add data visualization dashboard
- Use advanced models for higher accuracy

---

## 👩‍💻 Author

Developed as a Machine Learning + Flask Integration Project.
