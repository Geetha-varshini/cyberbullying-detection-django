# 🛡️ Toward a Multi-Modal Approach for Identification and Detection of Cyberbullying in Social Networks

<div align="center">

![Python](https://img.shields.io/badge/Python-3.7%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-Web_Framework-092E20?style=for-the-badge&logo=django&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Text_Analytics-4B8BBE?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

**An end-to-end Machine Learning & NLP web platform built with Django to detect, classify, and visualize cyberbullying behavior across social networks.**

</div>

---

## 📋 Table of Contents

- [📖 Abstract & Motivation](#-abstract--motivation)
- [✨ Key Features](#-key-features)
- [🏗️ System Architecture & ML Pipeline](#️-system-architecture--ml-pipeline)
- [📊 Model Performance & Benchmarks](#-model-performance--benchmarks)
- [💻 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🚀 Installation & Setup](#-installation--setup)
- [🧭 Usage Guide](#-usage-guide)
- [✅ Test Cases & Validation](#-test-cases--validation)
- [🌍 Real-World Applications](#-real-world-applications)
- [🔮 Limitations & Future Roadmap](#-limitations--future-roadmap)
- [📚 References](#-references)

---

## 📖 Abstract & Motivation

> **The Challenge:** Cyberbullying is a critical online threat affecting teenagers and adults alike, frequently leading to severe psychological distress, depression, and self-harm. Conventional rule-based filters fail to capture nuanced hostility, personal attacks, slang, and cross-platform abuse.

This platform addresses these gaps by combining **Natural Language Processing (NLP)** preprocessing with multi-model supervised learning (**SVM**, **Logistic Regression**, and **Naive Bayes**) inside an interactive **Django** web application. Trained on Twitter hate-speech and Wikipedia personal-attack datasets, the system classifies social content in real time into:
* 🚨 **`Offensive or Cyberbullying`**
* ✅ **`Non Offensive or Non Cyberbullying`**

---

## ✨ Key Features

<table>
<tr>
<td width="50%" valign="top">

### 👤 Remote User Portal (`Remote_User`)
* **🔐 Secure Authentication:** Account registration and login with full user profile management (`Username`, `Email`, `Mobile`, `Country`, `State`, `City`).
* **⚡ Real-Time Tweet Classifier:** Submit any tweet or social comment for instant cyberbullying detection.
* **🔍 Dataset Search & Interaction:** Browse analyzed records, submit new dataset entries, and engage via ratings, likes, dislikes, and reviews.
* **🪪 Profile Verification:** View and audit personal account details anytime.

</td>
<td width="50%" valign="top">

### 🛠️ Service Provider Dashboard (`Service_Provider`)
* **🛡️ Admin Gateway:** Dedicated login portal for system administrators and moderators.
* **🧠 One-Click Model Training:** Train and evaluate multiple classifiers directly on `train_tweets.csv` and `test_tweets.csv`.
* **📈 Interactive Visualizations:** Compare model accuracy and prediction ratios across **Bar**, **Line**, and **Pie Charts** (*CanvasJS*).
* **📥 Audit & CSV Export:** Inspect tweet-by-tweet classifications, view all registered users, and download `Predictions.csv`.

</td>
</tr>
</table>

---

## 🏗️ System Architecture & ML Pipeline

```
┌─────────────────────────┐     1. Raw Tweets & Comments     ┌───────────────────────────────┐
│     Data Ingestion      │ ───────────────────────────────► │       NLP Preprocessing       │
│ • Twitter Hate Speech   │                                  │ • Numeric & Punctuation Strip │
│ • Wikipedia Attack Data │                                  │ • Stop-Word Removal & Stemming│
└─────────────────────────┘                                  └───────────────┬───────────────┘
                                                                             │
                                                             2. Vectorization & Train/Test Split
                                                                             ▼
┌─────────────────────────┐     4. Interactive Dashboard     ┌───────────────────────────────┐
│    Django Web App       │ ◄─────────────────────────────── │  Multi-Model Classification   │
│ • Remote User Portal    │                                  │ • Support Vector Machine (SVM)│
│ • Service Provider Hub  │ ───────────────────────────────► │ • Logistic Regression (LR)    │
│ • CanvasJS Analytics    │     3. Live Inference / Train    │ • Naive Bayes (NB)            │
└─────────────────────────┘                                  └───────────────────────────────┘
```

### 🔄 Step-by-Step Processing Workflow
1. **Dataset Ingestion:** Loads labeled social network corpora (`train_tweets.csv`, `test_tweets.csv`, `Tweet_DataSets.xlsx`).
2. **Noise Removal:** Strips numeric characters, punctuation marks, and special tokens.
3. **Text Normalization:** Applies stop-word filtering and word stemming to standardize vocabulary.
4. **Feature Extraction & Split:** Converts normalized text into numerical feature vectors and partitions training/testing sets.
5. **Multi-Model Evaluation:** Benchmarks **SVM**, **Logistic Regression**, and **Naive Bayes** to select the highest-performing decision boundary.

---

## 📊 Model Performance & Benchmarks

Evaluated on the benchmark tweet dataset, **Support Vector Machine (SVM)** delivered the strongest classification accuracy at **98.50%**:

| Rank | Classifier Model | Accuracy | Core Advantage |
| :---: | :--- | :---: | :--- |
| 🥇 | **Support Vector Machine (SVM)** | **`98.50%`** | Finds optimal separating hyperplane in high-dimensional text spaces. |
| 🥈 | **Logistic Regression (LR)** | **`97.27%`** | Fast probabilistic classification on linearly separable features. |
| 🥉 | **Naive Bayes (NB)** | **`94.85%`** | Lightweight probabilistic baseline for rapid text categorization. |

### 📌 Dataset Classification Breakdown
* **Non-Offensive / Non-Cyberbullying:** `52.00%`
* **Offensive / Cyberbullying:** `48.00%`

---

## 💻 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Routing** | Python 3.7+, Django Framework |
| **Machine Learning & NLP** | Scikit-learn, Pandas, NumPy, AFINN |
| **Frontend & Charts** | HTML5, CSS3, JavaScript, CanvasJS, Django Templates |
| **Database** | SQLite3 / MySQL *(XAMPP compatible via `settings.py`)* |
| **System Baseline** | Dual-Core 1.6 GHz+ CPU, 4 GB RAM, 500 GB Storage |

---

## 📂 Project Structure

```
cyberbullying-detection-django/
├── README.md                                          # Project documentation
├── DataStructure.txt                                  # Database schema notes
├── Tweet_DataSets.xlsx                                # Supplementary Excel dataset
└── detection_of_cyberbullying/                        # Main Django Project Root
    ├── manage.py                                      # Django CLI utility
    ├── train_tweets.csv                               # Training dataset
    ├── test_tweets.csv                                # Testing dataset
    ├── Predictions.csv                                # Exported classification results
    ├── test_predictions_twitter_cyberbullying_analysis.csv
    │
    ├── detection_of_cyberbullying/                    # Core Configuration
    │   ├── settings.py                                # App, database & template settings
    │   ├── urls.py                                    # Root URL routing
    │   ├── wsgi.py                                    # WSGI server entry point
    │   └── asgi.py                                    # ASGI server entry point
    │
    ├── Remote_User/                                   # End-User Application
    │   ├── models.py                                  # Registration, posts & review models
    │   ├── views.py                                   # Auth, live prediction & search views
    │   ├── forms.py                                   # Input validation forms
    │   └── admin.py                                   # Admin model bindings
    │
    ├── Service_Provider/                              # Admin & Analytics Application
    │   ├── models.py                                  # Service provider models
    │   ├── views.py                                   # Model training, charts & CSV export
    │   └── admin.py                                   # Admin model bindings
    │
    └── Template/                                      # Frontend Templates & Media
        ├── images/                                    # UI backgrounds & visual assets
        └── htmls/
            ├── RUser/                                 # Remote User HTML views
            └── SProvider/                             # Service Provider dashboard & charts
```

---

## 🚀 Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Geetha-varshini/cyberbullying-detection-django.git
cd cyberbullying-detection-django/detection_of_cyberbullying
```

### 2️⃣ Set Up a Virtual Environment
```bash
python -m venv env

# Windows:
env\Scripts\activate

# macOS / Linux:
source env/bin/activate
```

### 3️⃣ Install Required Packages
```bash
pip install django pandas numpy scikit-learn afinn openpyxl
```

### 4️⃣ Initialize the Database
```bash
python manage.py makemigrations
python manage.py migrate
```

### 5️⃣ Run the Application
```bash
python manage.py runserver
```
> 🌐 Open your browser and navigate to **`http://127.0.0.1:8000/`**

---

## 🧭 Usage Guide

### 🔹 As a Remote User
1. Click **Register** on the landing page to create a user account.
2. Log in and navigate to **Predict Cyberbullying**.
3. Paste or type any tweet/comment and click **Predict** to receive an instant **`Offensive or Cyberbullying`** or **`Non Offensive or Non Cyberbullying`** classification.
4. Visit **View Your Profile** to review stored registration details.

### 🔹 As a Service Provider
1. Click **Service Provider** on the login page and sign in with administrator credentials.
2. Select **Train and Test Data Sets** to train the models and view exact accuracy metrics.
3. Click **View Trained and Tested Accuracy in Bar Chart** *(or toggle **Line Chart** / **Pie Chart**)* to inspect visual comparisons.
4. Review **View Cyberbullying Predict Type Details** and **Find Cyberbullying Prediction Ratio on Data Sets** for granular dataset insights.
5. Click **Download Cyber Bullying Prediction Data Sets** to export predictions as a `.csv` file.

---

## ✅ Test Cases & Validation

| TC # | Scenario | Input | Expected & Observed Behavior | Result |
| :---: | :--- | :--- | :--- | :---: |
| **TC-01** | Invalid Login | Wrong username/password | Displays invalid credential error | ✅ **Pass** |
| **TC-02** | Remote User Login | Valid user credentials | Redirects to User Prediction Dashboard | ✅ **Pass** |
| **TC-03** | Service Provider Login | Valid admin credentials | Redirects to Admin Analytics Dashboard | ✅ **Pass** |
| **TC-04** | Valid Text Input | Standard tweet string | Accepted and preprocessed cleanly | ✅ **Pass** |
| **TC-05** | Empty / Invalid Input | Blank text submission | Handled gracefully with prompt | ✅ **Pass** |
| **TC-06** | Bullying Detection | Offensive/abusive tweet | Classified as `Offensive or Cyberbullying` | ✅ **Pass** |
| **TC-07** | Non-Bullying Detection | Neutral/positive tweet | Classified as `Non Offensive or Non Cyberbullying` | ✅ **Pass** |
| **TC-08** | Result Rendering | Classification request | Output label displayed clearly in UI | ✅ **Pass** |

---

## 🌍 Real-World Applications

* **📱 Social Media Content Moderation:** Automated detection and flagging of abusive posts and replies.
* **🧒 Youth Online Safety:** Protecting children and teenagers across social and educational networks.
* **💚 Mental Health & Early Intervention:** Identifying online harassment triggers before escalation.
* **🎮 Gaming & Community Forums:** Real-time comment filtering in high-volume chat environments.
* **⚖️ Digital Forensics & Cybercrime:** Assisting safety teams in auditing targeted harassment campaigns.

---

## 🔮 Limitations & Future Roadmap

### ⚠️ Current Limitations
* Model precision depends on clean, well-labeled datasets; heavily noisy or obfuscated text can degrade accuracy.
* Rapidly evolving internet slang and coded harassment require periodic dataset updates and retraining.

### 🚀 Future Enhancements
* **🎭 True Multi-Modal Fusion:** Integrate image, video, and audio encoders alongside text using **Hierarchical Attention Networks (HAN)** to detect offensive memes, emojis, and video-based harassment.
* **🤖 Transformer Architectures:** Incorporate **BERT / RoBERTa** embeddings for deeper contextual understanding of sarcasm and implicit hostility.
* **🌐 Multilingual Detection:** Expand training corpora to support regional and international languages.
* **🔍 Explainable AI (XAI):** Highlight specific words or media cues driving each prediction to improve moderation transparency.

---

## 📚 References

1. **N. Kumar, J. Reganti**, *"Aggression Detection in Social Media using Deep Neural Networks,"* TRAC Workshop, 2018.
2. **P. Badjatiya, S. Gupta, M. Gupta, V. Varma**, *"Deep Learning for Hate Speech Detection in Tweets,"* WWW Conference, 2017.
3. **Z. Waseem, D. Hovy**, *"Hateful Symbols or Hateful People? Predictive Features for Hate Speech Detection on Twitter,"* NAACL, 2016.
4. **H. Dani, J. Li, H. Liu**, *"Sentiment Informed Cyberbullying Detection in Social Media,"* ECML PKDD, 2017.
5. **D. Soni, V. K. Singh**, *"See No Evil, Hear No Evil: Audio-Visual-Textual Cyberbullying Detection,"* CSCW, 2018.

---

<div align="center">

> *"Behind every screen is a real person—detecting cyberbullying is the first step toward protecting them."*

</div>
