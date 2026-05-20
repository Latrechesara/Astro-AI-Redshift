# 🚀 Astro AI RedShift – Intelligent Machine Learning Dashboard

## <img width="1327" height="589" alt="ASTROAI" src="https://github.com/user-attachments/assets/1732ee2c-6da3-40cf-85c9-156c0ea381e1" />
 Overview

Astro AI RedShift is an end-to-end **Machine Learning dashboard application** that combines predictive analytics, data exploration, and interactive visualization in a modern web interface.

The project covers the complete ML pipeline:

- Exploratory Data Analysis (EDA)
- Model training and comparison
- Feature selection
- Final model deployment
- Interactive dashboard for predictions and insights

Built using **Python, Dash, Plotly, and Machine Learning models**, the application allows users to interact with predictive analytics through a clean and intuitive web interface.

---

## 🌐 Live Demo

👉 **Try the live application here:**  
https://huggingface.co/spaces/hellosara/RedShift_App

<img width="1327" height="589" alt="ASTROAI" src="https://github.com/user-attachments/assets/857cdb26-cb76-402a-aee9-a9be10fff668" />

---

## ✨ Features

###  Data Analysis
- Exploratory data analysis
- Statistical summaries
- Correlation analysis
- Data visualization

###  Machine Learning
- Multiple model training
- Performance comparison
- Feature engineering
- Best model selection

###  Interactive Dashboard
- User-friendly interface
- Real-time prediction system
- Interactive charts
- Analytics dashboard pages

###  Deployment Ready
- Docker support
- Procfile configuration
- Hugging Face Spaces deployment

---

## 📂 Project Structure

```text
Astro-AI-Redshift/
│
├── app/
│   ├── assets/              # CSS, static files, styling
│   ├── models/              # Trained machine learning models
│   ├── pages/               # Dashboard pages
│   ├── Dockerfile           # Container deployment
│   ├── Procfile             # Process startup config
│   ├── app.py              # Main application entry point
│   └── requirements.txt     # Python dependencies
│
├── images/                  # Screenshots / assets
│
├── 1-Exploratory_Data_Analysis.ipynb
├── 2-Model_Training_Comparaison.ipynb
├── 3-Final_model.ipynb
│
├── experiment_results.csv
├── sel_features.csv
├── sel_target.csv
│
└── README.md
```

---

##  Technologies Used

- **Python**
- **Dash**
- **Plotly**
- **Pandas**
- **NumPy**
- **Scikit-learn**
- **Matplotlib**
- **Jupyter Notebook**
- **Docker**
- **Hugging Face Spaces**

---

##  Machine Learning Workflow

### 1. Exploratory Data Analysis
- Dataset inspection
- Missing value handling
- Feature distributions
- Correlation heatmaps
- Visual analytics

### 2. Model Training & Comparison
- Train multiple ML models
- Compare model performance
- Select best-performing algorithm

### 3. Final Model Pipeline
- Feature selection
- Hyperparameter optimization
- Final prediction pipeline

### 4. Deployment
- Interactive Dash dashboard
- Hugging Face Spaces deployment
- Containerized deployment support

---

## Results

Model evaluation results are stored in:

- `experiment_results.csv`

Metrics may include:
<img width="1189" height="540" alt="metrics" src="https://github.com/user-attachments/assets/4783cb53-0623-4d44-a9e1-d8a43318faba" />



---

##  Installation

### Clone repository

```bash
git clone https://github.com/yourusername/Astro-AI-Redshift.git
cd Astro-AI-Redshift
```

### Install dependencies

```bash
pip install -r app/requirements.txt
```

### Run locally

```bash
python app/app.py
```

---

## 🐳 Run with Docker

Build image:

```bash
docker build -t astro-ai-redshift ./app
```

Run container:

```bash
docker run -p 8050:8050 astro-ai-redshift
```

---

## 💻 Usage

1. Launch the application
2. Navigate through dashboard pages
3. Input predictive parameters
4. View predictions and analytics

---

## 📸 Screenshots

<img width="1318" height="560" alt="ANALYSIS" src="https://github.com/user-attachments/assets/27b6ff07-83e7-4573-a1df-1c9ae930e831" />

---

## 🎯 Project Goals

This project aims to:

- Build an end-to-end ML application
- Compare predictive models
- Deploy interactive analytics dashboards
- Deliver real-time machine learning insights

---

## 👩‍💻 Author

**Sara Latreche**  
Data Scientist | Full-Stack Developer | Theoretical Physics Graduate

---

## 📜 License

This project is intended for educational, research, and portfolio purposes.
