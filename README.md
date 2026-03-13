# 🧠 ThyroidDetect — AI Thyroid Disease Predictor

> An advanced medical diagnostic web application that utilizes Machine Learning to predict thyroid disorders (Hypothyroid/Hyperthyroid) based on clinical parameters, laboratory results (TSH, T3, T4U), and patient history.

---

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.3+-black?style=for-the-badge&logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-orange?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

</div>

---

## 👨‍💻 Developer

| Field | Details |
|---|---|
| **Name** | Anmol Panchal |
| **Branch** | B.Tech — Computer Science Engineering |
| **Year** | 2nd Year |
| **Course** | Data Science |
| **Email** | panchalji9705@gmail.com |
| **Phone** | +91 77422 03252 |

---

## 📌 Project Overview

**ThyroidDetect** is a full-stack Healthcare Data Science project designed to assist in the early detection of thyroid conditions. Built using real-world clinical data, the application uses a trained Machine Learning model to analyze **21 distinct features**—ranging from simple demographics like age and sex to complex hormonal levels like TSH and FTI.

The application features a robust **Feature-Mapping Engine** that automatically synchronizes the web form with the model's internal requirements, ensuring that even if the dataset column names change, the application remains functional and accurate.

---

## ✨ Key Features

- 🧬 **Smart Feature Mapping** — Automatically maps HTML form inputs (snake_case) to model features (spaces/Title Case) using a normalization engine.
- 🧪 **Comprehensive Analysis** — Analyzes TSH, T3, TT4, T4U, and FTI levels alongside clinical symptoms.
- 🛡️ **Fail-Safe Demo Mode** — If the model file is missing, the app switches to a rule-based logic to ensure the UI remains testable.
- 📊 **Patient History Tracking** — In-memory storage for recent tests, allowing users to compare results over time.
- 📈 **Confidence Metrics** — Uses `predict_proba` to show the mathematical probability/certainty of the diagnosis.
- 👤 **Session Management** — Personalized dashboard experience with secure login/logout functionality.
- 📱 **Adaptive UI** — Modern, clean dashboard designed for medical professionals and patients alike.

---

## 🗂️ Project Structure
ThyroidDetect/
│
├── app.py                  ← Flask backend (Logic, Mapping & Prediction)
├── thyroid_model.pkl       ← Saved ML model (RandomForest/XGBoost)
├── requirements.txt        ← Python dependencies
├── README.md               ← This file
│└── templates/
├── login.html          ← User authentication page
├── dashboard.html      ← Diagnostic form & result visualization
├── history.html        ← Historical patient records
└── about.html          ← Technical details & developer profile
---

## ⚙️ Prediction Pipeline

The application processes user input through a specialized transformation layer:

User Input (Form)
│
▼
Capture Raw Data     → Extracts values from Flask request.form
│
▼
Normalization        → Converts keys to lowercase and replaces underscores
│
▼
Value Mapping        → Converts "Male/Female" to 1/0 and strings to floats
│
▼
Default Handling     → Fixes "Missing Value" errors by defaulting unchecked boxes to 0
│
▼
DataFrame Building   → Reconstructs the exact column order required by the model
│
▼
Model Prediction     → model.predict() + model.predict_proba()
│
▼
Final: Positive / Negative + Confidence %
---

## 📊 Dataset & Features

The model is trained on the UCI Thyroid Disease Dataset, focusing on the following key features:

| Category | Features |
|---|---|
| **Demographics** | Age, Sex |
| **Medication** | On Thyroxine, Antithyroid Meds, Lithium, I131 Treatment |
| **Symptoms** | Sick, Pregnant, Thyroid Surgery, Goitre, Tumor |
| **Lab Results** | **TSH**, **T3**, **TT4**, **T4U**, **FTI** |

---
Made with ❤️ by <strong>Anmol Panchal</strong> · B.Tech CSE, 2nd Year · Data Science</div>