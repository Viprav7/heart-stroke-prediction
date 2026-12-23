# ❤️ Heart Stroke Prediction System

A Machine Learning-powered web application that predicts the likelihood of heart disease based on user-provided medical parameters. Built using Python, Scikit-learn, and Streamlit.

## 🌐 Live Demo

**Try the application:** [[Insert your Streamlit deployment URL](https://heart-stroke-prediction-7.streamlit.app/)]

## 📸 Screenshots

### Application Interface
![Application Interface](screenshots/homepage.png)

### Prediction Results
![Prediction Results](screenshots/prediction.png)

> Replace these image paths with your actual screenshots.

## 📌 Project Overview

This project uses a K-Nearest Neighbors (KNN) classification model to predict the likelihood of heart disease based on various health-related parameters.

Users can enter their medical information through an interactive Streamlit interface and receive a model-generated prediction.

## ✨ Features

- Interactive web interface built with Streamlit.
- Heart disease prediction using a trained KNN model.
- Input fields for various health parameters.
- Preprocessing using a saved feature scaler.
- Model and preprocessing components loaded using Joblib.
- Real-time predictions based on user input.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Scikit-learn | Machine Learning |
| KNN | Classification algorithm |
| Joblib | Model serialization |
| Streamlit | Web application |

## 🧠 Machine Learning Workflow

1. Data preprocessing and preparation.
2. Feature scaling.
3. Training the KNN classification model.
4. Saving the trained model and preprocessing objects.
5. Loading the saved model into the Streamlit application.
6. Generating predictions from user inputs.

## 📂 Project Structure

```text
heart-stroke-prediction/
│
├── app.py
├── heart_columns.pkl
├── heart_scaler.pkl
├── knn_heart_model.pkl
├── requirements.txt
├── README.md
│
└── screenshots/
    ├── homepage.png
    └── prediction.png
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Viprav7/heart-stroke-prediction.git
```

### 2. Navigate to the project directory

```bash
cd heart-stroke-prediction
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python -m streamlit run app.py
```

The application will open in your browser at:

`http://localhost:8501`

## 📊 Model Information

- **Algorithm:** K-Nearest Neighbors (KNN)
- **Task:** Binary Classification
- **Model persistence:** Joblib
- **Preprocessing:** Feature scaling

## ⚠️ Disclaimer

This application is developed for educational and demonstration purposes only. Its predictions are not medical diagnoses and should not be used as a substitute for professional medical advice.

## 👨‍💻 Contributors

- **Viprav Gandamwar** — [GitHub](https://github.com/Viprav7)
- **[Friend's Name]** — [GitHub Profile]

## ⭐ Support

If you find this project interesting, consider giving the repository a star!
