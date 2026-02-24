# ❤️ Heart Risk Prediction Web Application

## 📌 Overview
This project is a Machine Learning-based Heart Risk Prediction system built using Flask and Random Forest Classifier.  
It predicts heart disease risk levels (Low, Medium, High) based on medical input features provided by the user through a web form.

---

## 🛠 Technologies Used
- Python
- Flask
- Pandas
- Scikit-learn
- RandomForestClassifier
- HTML (Frontend)

---

## 🧠 Machine Learning Workflow

### 1️⃣ Load Dataset
```python
df = pd.read_csv(r"C:\Users\USer\Documents\Heart Risk Prediction\heart_final (1).csv")
```

### 2️⃣ Feature Selection
```python
selected_features = [
    "age",
    "sex",
    "chest pain type",
    "resting bp s",
    "cholesterol",
    "max heart rate",
    "oldpeak"
]

X = df[selected_features]
y = df["target"]
```

### 3️⃣ Train-Test Split
```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42
)
```

### 4️⃣ Model Training
```python
rf_clf = RandomForestClassifier(n_estimators=100, random_state=42)
rf_clf.fit(X_train, y_train)
```

### 5️⃣ Model Evaluation
```python
y_pred = rf_clf.predict(X_test)

accuracy = accuracy_score(y_test, y_pred)
conf_matrix = confusion_matrix(y_test, y_pred)
classification_rep = classification_report(y_test, y_pred)
```

Evaluation Metrics:
- Accuracy Score
- Confusion Matrix
- Classification Report

---

## 🌐 Flask Web Application

### Home Route
```python
@app.route('/')
def home():
    return render_template('index.html')
```

### Prediction Route
```python
@app.route("/predict", methods=["POST"])
def predict():
    age = float(request.form["age"])
    sex = float(request.form["sex"])
    chest_pain_type = float(request.form["chest_pain_type"])
    resting_bp_s = float(request.form["resting_bp_s"])
    cholesterol = float(request.form["cholesterol"])
    max_heart_rate = float(request.form["max_heart_rate"])
    oldpeak = float(request.form["oldpeak"])

    input_data = [[
        age, sex, chest_pain_type,
        resting_bp_s, cholesterol,
        max_heart_rate, oldpeak
    ]]

    prediction = rf_clf.predict(input_data)
    prediction_proba = rf_clf.predict_proba(input_data)

    predicted_class = prediction[0]
    predicted_probabilities = dict(
        zip(rf_clf.classes_, prediction_proba[0])
    )

    return render_template(
        'index.html',
        predicted_class=predicted_class,
        predicted_probabilities=predicted_probabilities
    )
```

---

## 🚀 How to Run the Project

1. Install required libraries:
```bash
pip install flask pandas scikit-learn
```

2. Run the application:
```bash
python app.py
```

3. Open in browser:
```
http://127.0.0.1:5000/
```

---

## 📁 Project Structure
```
Heart-Risk-Prediction/
│
├── app.py
├── heart_final.csv
├── templates/
│   └── index.html
```

---

## 🎯 Output
- Predicted Heart Risk Class
- Probability Score for Each Class
- Real-time Prediction via Web Interface

---

## 📌 Conclusion
This project demonstrates:
- End-to-End Machine Learning Workflow
- Classification using Random Forest
- Model Evaluation Techniques
- Integration of ML Model with Flask
- Real-Time Web-Based Prediction System
