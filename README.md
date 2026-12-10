<div align="center">

# 🧠 Mental Health Score Predictor

**An end-to-end machine learning web application that predicts a student's mental health score based on lifestyle, academic, behavioral, and social media factors.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://mental-health-score-predictor-1-idwp.onrender.com)
[![API Docs](https://img.shields.io/badge/API_Docs-Swagger_UI-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)](https://mental-health-score-predictor-kxq7.onrender.com/docs)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

</div>

---

## 📌 Overview

Mental health and well-being are closely tied to daily habits, academic pressure, and digital behavior. This project demonstrates a complete **end-to-end machine learning deployment workflow**—combining a trained **Random Forest Regressor**, a **FastAPI** REST backend, and a responsive **HTML/CSS/JS** frontend deployed separately on **Render**.

Users submit their lifestyle and behavioral inputs through the web interface and receive a real-time, model-generated mental health score from the deployed API.

> [!NOTE]
> **Educational Disclaimer:** This is an educational machine learning project, not a clinical assessment tool. Predictions should not be used to diagnose mental health conditions or replace professional medical advice.

---

## ✨ Key Features

* **ML-Powered Predictions:** Uses a trained `RandomForestRegressor` serialized with `Joblib`.
* **Multi-Factor Input Support:** Captures demographic, academic, lifestyle, behavioral, and social media metrics.
* **Interactive Web Interface:** Clean frontend with client-side input validation and a visual score display.
* **RESTful API:** Built with FastAPI and Pydantic for strict request validation and JSON responses.
* **Decoupled Cloud Deployment:** Frontend and backend hosted independently on Render.

---

## 📊 Input Features

The model evaluates **12 user-provided inputs** across five categories, plus a backend-derived **grouped-country** feature generated prior to inference:

| Category | Features |
| :--- | :--- |
| **Demographic** | Age, Gender, Country |
| **Academic** | Academic Level, Study Hours |
| **Social Media** | Most-Used Platform, Purpose of Use, Average Daily Usage Hours, Daily Unlocks |
| **Lifestyle** | Sleep Hours per Night, Physical Activity Hours |
| **Behavioral** | Perceived Stress Level |

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Python |
| **Data Processing** | Pandas |
| **Machine Learning** | Scikit-learn, Joblib |
| **Backend & Validation** | FastAPI, Pydantic |
| **Frontend** | HTML, CSS, JavaScript |
| **Version Control & Hosting** | Git, GitHub, Render |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[👤 User] --> B[🌐 Frontend: HTML / CSS / JS<br/>Form Collection & Validation]
    B -->|POST /predict| C[⚡ FastAPI Backend]
    C --> D[✅ Pydantic Input Validation]
    D --> E[⚙️ Feature Preparation<br/>+ Grouped-Country Derivation]
    E --> F[🌲 Random Forest Regressor]
    F -->|JSON Response| G[📊 Frontend Visual Score Display]
