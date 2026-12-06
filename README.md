<div align="center">

# 🧠 Neural Model Calibration Engine

### Automatically calibrate confidence scores using Temperature Scaling, Isotonic Regression, Conformal Methods & Calibration Metrics

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org)
[![TailwindCSS](https://img.shields.io/badge/Tailwind-3.0+-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)
[![Gemini](https://img.shields.io/badge/Gemini-API-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**A full-stack practice project for ML model confidence calibration with AI-powered insights**

[Features](#-features) • [Tech Stack](#-tech-stack) • [Quick Start](#-quick-start) • [API Docs](#-api-endpoints) • [Calibration Theory](#-calibration-theory) • [Screenshots](#-screenshots)

</div>

---

## 📖 Table of Contents

- [About the Project](#-about-the-project)
- [Why Calibration Matters](#-why-calibration-matters)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Quick Start Guide](#-quick-start-guide)
- [Environment Variables](#-environment-variables)
- [Database Schema](#-database-schema)
- [API Endpoints](#-api-endpoints)
- [Calibration Theory](#-calibration-theory)
- [Calibration Metrics](#-calibration-metrics)
- [Gemini AI Integration](#-gemini-ai-integration)
- [Screenshots](#-screenshots)
- [Sample Datasets](#-sample-datasets)
- [Testing](#-testing)
- [Troubleshooting](#-troubleshooting)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)
- [Acknowledgements](#-acknowledgements)

---

## 🎯 About the Project

**Neural Model Calibration Engine** is a full-stack web application that helps data scientists and ML engineers **calibrate their model's confidence scores**.

Modern deep neural networks are often **overconfident** — they say "99% confident" but are only correct 70% of the time. This project provides a complete pipeline to:

1. **Upload** prediction data (confidence scores + true labels)
2. **Apply** multiple calibration techniques
3. **Measure** calibration quality using standard metrics
4. **Visualize** reliability diagrams and calibration curves
5. **Get AI-powered insights** from Google Gemini explaining the results

### 🎓 What You'll Learn

- **Post-hoc calibration** techniques used in production ML
- **Conformal prediction** for uncertainty quantification
- **ECE, MCE, Brier Score** — how to measure calibration
- **Full-stack development** with FastAPI + React
- **LLM integration** (Gemini API) for ML explainability
- **Reliability diagrams** and calibration visualization

> ⚠️ **Note:** This is a **practice/learning project** — not production-grade. No authentication, no Docker, no CI/CD. Runs entirely on **CPU** — no GPU needed. Uses **SQLite** for simplicity. Perfect for students, interviews, and portfolio.

---

## 🤔 Why Calibration Matters

Imagine a self-driving car's ML model says it's **99% confident** there's no pedestrian in front. If it's actually **wrong 30% of the time** at that confidence level — that's a disaster.

**Calibration** ensures that:
> When a model says **"I'm 90% confident"** → it should be correct **90% of the time**.

### Real-World Impact

| Domain | Why Calibration Matters |
|--------|------------------------|
| **Medical Diagnosis** | Overconfident models miss diseases |
| **Autonomous Vehicles** | Miscalibrated confidence = safety risk |
| **Finance** | Risk assessment needs honest probabilities |
| **Active Learning** | Calibrated scores = better sample selection |
| **Ensemble Methods** | Weighting depends on calibrated confidence |

### The Problem Visualized



This project **fixes** the overconfidence problem using three proven techniques.

---

## ✨ Features

### 🎯 Core Calibration Methods

- ✅ **Temperature Scaling** — Single-parameter logit scaling (Guo et al., 2017)
- ✅ **Isotonic Regression** — Non-parametric monotonic calibration
- ✅ **Conformal Prediction** — Prediction sets with coverage guarantees
- ✅ **Split Conformal** — Efficient quantile-based calibration

### 📊 Calibration Metrics

- ✅ **ECE** — Expected Calibration Error (bin-wise)
- ✅ **MCE** — Maximum Calibration Error
- ✅ **Brier Score** — Probabilistic accuracy
- ✅ **NLL** — Negative Log-Likelihood
- ✅ **Reliability Diagram** data
- ✅ **Before/After comparison**

### 🎨 Beautiful Interactive UI

- ✅ **Dark glassmorphism** design with gradients
- ✅ **Drag & drop** CSV upload
- ✅ **Interactive charts** (Recharts)
- ✅ **Temperature slider** for real-time tuning
- ✅ **Responsive** design (mobile + desktop)
- ✅ **Toast notifications** and loading states
- ✅ **History tracking** of all calibration runs

### 🤖 AI-Powered Insights (Gemini)

- ✅ **Auto-explain** calibration results in plain English
- ✅ **Ask Gemini** questions about your results
- ✅ **Method recommendations** based on data
- ✅ **Metric interpretation** in simple language

### 🗄️ Data Management

- ✅ **SQLite** persistent storage
- ✅ **Full history** of all runs
- ✅ **CSV export** of results
- ✅ **Sample datasets** included

---

## 🛠 Tech Stack

### Backend

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Python** | 3.10+ | Core language |
| **FastAPI** | 0.104+ | REST API framework |
| **Uvicorn** | 0.24+ | ASGI server |
| **SQLAlchemy** | 2.0+ | ORM for SQLite |
| **Pandas** | 2.0+ | Data manipulation |
| **NumPy** | 1.24+ | Numerical computing |
| **Scikit-learn** | 1.3+ | Isotonic regression |
| **SciPy** | 1.11+ | Optimization (Temperature) |
| **Pydantic** | 2.0+ | Data validation |
| **google-generativeai** | 0.3+ | Gemini API client |
| **pytest** | 7.4+ | Testing |

### Frontend

| Technology | Version | Purpose |
|-----------|---------|---------|
| **React** | 18+ | UI framework |
| **Vite** | 5+ | Build tool |
| **TailwindCSS** | 3.4+ | Styling |
| **React Router** | 6+ | Routing |
| **Axios** | 1.6+ | HTTP client |
| **Recharts** | 2.10+ | Charts |
| **Lucide React** | 0.300+ | Icons |
| **React Hot Toast** | 2.4+ | Notifications |
| **Framer Motion** | 10+ | Animations |

### Database & AI

| Technology | Purpose |
|-----------|---------|
| **SQLite 3** | Local database (file-based) |
| **Google Gemini 1.5 Flash** | AI insights (free tier) |

---

## 📁 Project Structure



---

## 🚀 Quick Start Guide

### Prerequisites

Make sure you have these installed:

- **Python 3.10+** → [Download](https://python.org/downloads)
- **Node.js 18+** → [Download](https://nodejs.org)
- **Git** → [Download](https://git-scm.com)
- **Gemini API Key** → [Get Free Key](https://aistudio.google.com/app/apikey)

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/neural-calibration-engine.git
cd neural-calibration-engine

# Navigate to backend
cd backend

# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Mac/Linux)
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Copy env template
cp .env.example .env


# Navigate to frontend
cd frontend

# Install dependencies
npm install

# Create .env file
echo "VITE_API_URL=http://localhost:8000" > .env

# Run development server
npm run dev