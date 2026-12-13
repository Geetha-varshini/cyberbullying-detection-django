# 🛡️ Cyberbullying Detection System

A machine learning-powered web application built with **Django** and **Python** designed to detect, classify, and analyze cyberbullying behavior on social media platforms (specifically Twitter/X datasets). 

The system features a dual-role architecture separating **Remote Users** (who submit tweets/datasets for analysis and interaction) from **Service Providers** (administrators who train models, analyze prediction ratios, view visual analytics, and export prediction reports).

---

## 📋 Table of Contents
- [Features](#-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Datasets](#-datasets)
- [Installation & Setup](#-installation--setup)
- [Usage Guide](#-usage-guide)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

### 👤 Remote User Module (`Remote_User`)
* **User Authentication:** Secure registration, login, and profile management (`Register1.html`, `login.html`, `ViewYourProfile.html`).
* **Dataset & Tweet Submission:** Users can upload or input tweet details for real-time cyberbullying classification (`Add_DataSet_Details.html`).
* **Search & Exploration:** Search through analyzed datasets and view community interactions (`Search_DataSets.html`).
* **Engagement & Feedback:** Users can rate, like, dislike, and leave reviews/feedback on analyzed posts.

### 🛠️ Service Provider Module (`Service_Provider`)
* **Admin Authentication:** Dedicated login portal for service providers (`serviceproviderlogin.html`).
* **Model Training & Evaluation:** Train machine learning classification models directly from the dashboard (`train_model.html`).
* **Cyberbullying Classification:** View detailed breakdowns of predicted cyberbullying types (`View_Cyberbullying_Predict_Type.html`).
* **Ratio & Statistical Analysis:** Calculate and inspect the ratio of cyberbullying vs. non-cyberbullying content (`Find_Cyberbullying_Prediction_Ratio.html`).
* **Interactive Data Visualizations:** Graphical charts displaying prediction distributions, user likes, and dislikes (`charts.html`, `charts1.html`, `likeschart.html`, `dislikeschart.html`).
* **User Management:** Monitor all registered remote users (`View_Remote_Users.html`).
* **Data Export:** Download complete cyberbullying prediction results as CSV files (`Download_Cyber_Bullying_Prediction.html`).

---

## 🏗️ System Architecture

```
┌───────────────────┐       Submits Tweets / Datasets       ┌──────────────────────────┐
│    Remote User    │ ────────────────────────────────────► │   Django Web Backend     │
│  (Web Interface)  │ ◄──────────────────────────────────── │  (NLP & ML Classifier)   │
└───────────────────┘       Views Predictions & Ratings     └────────────┬─────────────┘
                                                                         │
                                                           Trains & Evaluates Models
                                                                         │
┌───────────────────┐       Manages Users & Exports CSV     ┌────────────▼─────────────┐
│ Service Provider  │ ◄───────────────────────────────────► │   Analytics & Storage    │
│ (Admin Dashboard) │                                       │ (SQLite/MySQL & Datasets)│
└───────────────────┘                                       └──────────────────────────┘
```

---

## 💻 Tech Stack

* **Backend Framework:** Django (Python 3.7+)
* **Machine Learning & NLP:** Scikit-learn, Pandas, NumPy, AFINN (Sentiment/Lexicon Analysis)
* **Frontend:** HTML5, CSS3, JavaScript, Django Templates
* **Database:** SQLite3 / MySQL (configurable in `settings.py`)
* **Data Formats:** CSV, Excel (`.xlsx`)

---

## 📂 Project Structure

```text
Detection/
├── DataStructure.txt                  # Database schema and data structure notes
├── Tweet_DataSets.xlsx                # Raw tweet dataset in Excel format
└── detection_of_cyberbullying/        # Main Django Project Root
    ├── manage.py                      # Django command-line utility
    ├── Predictions.csv                # Generated model predictions output
    ├── train_tweets.csv               # Training dataset
    ├── test_tweets.csv                # Testing dataset
    ├── test_predictions_twitter_cyberbullying_analysis.csv
    │
    ├── detection_of_cyberbullying/    # Core Project Configuration
    │   ├── settings.py                # Django settings, database, and app configs
    │   ├── urls.py                    # Root URL routing
    │   ├── wsgi.py                    # WSGI entry point
    │   └── asgi.py                    # ASGI entry point
    │
    ├── Remote_User/                   # End-User Application
    │   ├── models.py                  # Models for users, client posts, and reviews
    │   ├── views.py                   # User authentication, post submission, and search logic
    │   ├── forms.py                   # Django forms for user input
    │   └── admin.py                   # Admin panel registrations
    │
    ├── Service_Provider/              # Admin & ML Application
    │   ├── models.py                  # Service provider data models
    │   ├── views.py                   # ML model training, ratio calculation, and chart generation
    │   └── admin.py                   # Admin panel registrations
    │
    └── Template/                      # Frontend Assets & Templates
        ├── images/                    # UI backgrounds and login/register graphics
        └── htmls/
            ├── RUser/                 # Remote User HTML templates
            └── SProvider/             # Service Provider HTML templates & charts
```

---

## 📊 Datasets

The repository includes pre-packaged datasets for training, testing, and validation:
* `train_tweets.csv` — Labeled tweets used to train the cyberbullying detection classifier.
* `test_tweets.csv` — Unseen tweet data used to evaluate model accuracy.
* `Tweet_DataSets.xlsx` — Supplementary structured tweet records.
* `Predictions.csv` & `test_predictions_twitter_cyberbullying_analysis.csv` — Output files storing classification labels and confidence metrics.

---

## 🚀 Installation & Setup

### 1. Prerequisites
Ensure you have **Python 3.7+** installed on your system.

### 2. Clone the Repository
```bash
git clone https://github.com/your-username/cyberbullying-detection.git
cd cyberbullying-detection/Detection/detection_of_cyberbullying
```

### 3. Set Up a Virtual Environment (Recommended)
*(Note: Avoid committing the local `venv/` folder to GitHub; create a fresh virtual environment locally).*
```bash
python -m venv env

# On Windows:
env\Scripts\activate

# On macOS/Linux:
source env/bin/activate
```

### 4. Install Dependencies
Install Django and the required data science libraries:
```bash
pip install django pandas numpy scikit-learn afinn openpyxl
```

### 5. Configure the Database
Apply the existing Django migrations to set up the database tables:
```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Run the Development Server
```bash
python manage.py runserver
```
Open your browser and navigate to: **`http://127.0.0.1:8000/`**

---

## 📖 Usage Guide

1. **As a Remote User:**
   * Navigate to the registration page (`/Register1/`) to create an account.
   * Log in with your credentials.
   * Submit tweet text or dataset details to check for cyberbullying classification.
   * Browse existing datasets, rate predictions, and manage your user profile.

2. **As a Service Provider:**
   * Navigate to the Service Provider login portal (`/serviceproviderlogin/`).
   * Click **Train Model** to train the classifier on `train_tweets.csv` and view accuracy metrics.
   * Explore **Prediction Types** and **Prediction Ratios** to audit flagged content.
   * View visual analytics under **Charts** (prediction ratios, likes, and dislikes).
   * Export the complete results via **Download Cyberbullying Prediction**.

---

## 💡 Best Practices for Repository Maintenance
Before pushing this project to GitHub, consider adding a `.gitignore` file to exclude local environment and IDE files:
```gitignore
venv/
.idea/
__pycache__/
*.pyc
db.sqlite3
```

---

## 🤝 Contributing

Contributions are welcome! To contribute:
1. Fork the repository.
2. Create a new feature branch (`git checkout -b feature/improvement`).
3. Commit your changes (`git commit -m "Add new feature"`).
4. Push to the branch (`git push origin feature/improvement`).
5. Open a Pull Request.

---

---

> *"Behind every screen is a real person—detecting cyberbullying is the first step toward protecting them."*
