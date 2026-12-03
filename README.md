# Heart Disease Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

## Live Demo

[![Launch Application](https://img.shields.io/badge/Launch%20Application-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://predictyourheartdisease.streamlit.app/)

**Live Application:** https://predictyourheartdisease.streamlit.app/

Experience the interactive Heart Disease Prediction application powered by Machine Learning and Streamlit.

## Project Overview

Heart Disease Prediction is a machine learning-powered web application designed to classify the presence of heart disease based on clinical and physiological parameters.

The application uses a trained K-Nearest Neighbors (KNN) classification model to analyze 11 patient health parameters and generate a binary prediction through an interactive Streamlit interface.

The project demonstrates an end-to-end machine learning workflow, including data preprocessing, categorical feature encoding, feature scaling, model inference and web application integration.

## Objectives

- Explore the application of machine learning in healthcare.
- Classify heart disease using relevant clinical parameters.
- Implement a K-Nearest Neighbors classification model.
- Develop an interactive and user-friendly prediction interface.
- Integrate a pre-trained machine learning model into a web application.
- Demonstrate an end-to-end machine learning inference pipeline.

## Key Features

- Interactive Streamlit web interface.
- Eleven clinical and physiological input parameters.
- Pre-trained KNN classification model.
- Automated one-hot encoding of categorical inputs.
- Automatic feature alignment with training data.
- Feature scaling using a saved scaler.
- Instant binary classification results.
- Reusable serialized machine learning artifacts.
- Lightweight architecture with local model inference.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web application |
| Scikit-learn | Machine learning and preprocessing |
| Pandas | Data manipulation and feature alignment |
| Joblib | Model serialization and deserialization |
| Git | Version control |
| GitHub | Source code management |

## Machine Learning Algorithm

### K-Nearest Neighbors (KNN)

K-Nearest Neighbors is a supervised machine learning algorithm used for classification and regression tasks.

For classification, KNN identifies the nearest data points to a given input based on a distance metric and assigns a class according to the labels of its neighboring data points.

KNN is particularly sensitive to differences in feature scales. Therefore, feature scaling is applied before generating predictions to prevent features with larger numerical ranges from disproportionately influencing distance calculations.

## Dataset

The application's feature schema matches the Heart Failure Prediction Dataset available on Kaggle.

**Reference Dataset:** [Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)

The reference dataset contains:

- 918 patient records.
- 11 independent input features.
- 1 binary target variable.
- Numerical and categorical clinical parameters.

The dataset combines records from five previously existing heart disease datasets, with duplicate records removed.

The dataset itself is not included in this repository. The exact training dataset version and evaluation methodology are yet to be documented.

## Input Parameters

| Parameter | Description |
|---|---|
| Age | Age of the patient in years |
| Sex | Sex category recorded in the dataset |
| Chest Pain Type | Classification of chest pain |
| Resting Blood Pressure | Resting blood pressure in mm Hg |
| Cholesterol | Serum cholesterol in mg/dL |
| Fasting Blood Sugar | Whether fasting blood sugar exceeds 120 mg/dL |
| Resting ECG | Resting electrocardiogram classification |
| Maximum Heart Rate | Maximum heart rate achieved |
| Exercise-Induced Angina | Whether angina occurs during exercise |
| Oldpeak | ST depression associated with exercise relative to rest |
| ST Slope | Slope of the peak exercise ST segment |

### Categorical Feature Definitions

**Chest Pain Type**

| Value | Description |
|---|---|
| TA | Typical Angina |
| ATA | Atypical Angina |
| NAP | Non-Anginal Pain |
| ASY | Asymptomatic |

**Resting ECG**

| Value | Description |
|---|---|
| Normal | Normal ECG classification |
| ST | ST-T wave abnormality |
| LVH | Left Ventricular Hypertrophy classification |

**Exercise-Induced Angina**

| Value | Description |
|---|---|
| Y | Yes |
| N | No |

**ST Slope**

| Value | Description |
|---|---|
| Up | Upsloping |
| Flat | Flat |
| Down | Downsloping |

## System Architecture

```mermaid
flowchart TD
    A[User Input] --> B[Streamlit Interface]
    B --> C[Raw Input Dictionary]
    C --> D[One-Hot Encoding]
    D --> E[Pandas DataFrame]
    E --> F[Feature Alignment]
    F --> G[Feature Scaling]
    G --> H[Trained KNN Model]
    H --> I{Model Prediction}
    I -->|Class 0| J[Heart Disease Absent Prediction]
    I -->|Class 1| K[Heart Disease Present Prediction]
```

## Prediction Workflow

### 1. User Input

The user provides 11 clinical parameters through sliders, dropdown menus and numerical input fields.

### 2. Categorical Encoding

Categorical features are converted into numerical representations using one-hot encoding.

### 3. DataFrame Creation

The processed input dictionary is converted into a Pandas DataFrame.

### 4. Feature Alignment

The input features are aligned with the expected training columns. Missing one-hot encoded columns are assigned a value of zero.

### 5. Feature Scaling

The input features are transformed using the previously saved scaler.

### 6. Model Prediction

The scaled input is passed to the trained KNN classifier.

### 7. Result Visualization

The prediction is displayed through the Streamlit interface using color-coded messages.

## Project Structure

```
Heart_Disease_Prediction/
│
├── app.py
├── heart_columns.pkl
├── heart_scaler.pkl
├── knn_heart_model.pkl
└── README.md
```

### File Description

| File | Description |
|---|---|
| app.py | Streamlit application and prediction pipeline |
| knn_heart_model.pkl | Serialized trained KNN classification model |
| heart_scaler.pkl | Saved feature scaling object |
| heart_columns.pkl | Expected feature names and column order |
| README.md | Project documentation |

## Installation and Setup

### Prerequisites

- Python 3
- pip
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/AbhinavGuptaaa/Heart_Disease_Prediction.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Heart_Disease_Prediction
```

### Step 3: Create a Virtual Environment (Optional)

```bash
python3 -m venv venv
```

Activate the environment on macOS or Linux:

```bash
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
python3 -m pip install streamlit pandas scikit-learn joblib
```

For compatibility with serialized model files, the original training library versions may be required.

### Step 5: Run the Application

```bash
python3 -m streamlit run app.py
```

### Step 6: Open the Application

Navigate to the following address in your browser:

```
http://localhost:8501
```

## How to Use

1. Launch the Streamlit application.
2. Enter the required clinical parameters.
3. Select the appropriate categorical values.
4. Click the **Predict** button.
5. View the classification generated by the KNN model.

## Prediction Output

| Model Output | Interpretation |
|---|---|
| 0 | Model predicts the absence of heart disease |
| 1 | Model predicts the presence of heart disease |

The current application displays these outputs as low-risk and high-risk messages. However, the model performs binary classification rather than clinically validated future-risk estimation.

## Model Evaluation

The following evaluation metrics are relevant for assessing the performance of the classification model:

- Accuracy
- Precision
- Recall (Sensitivity)
- Specificity
- F1 Score
- Confusion Matrix
- ROC-AUC Score

Verified evaluation results will be documented after testing the model on unseen data.

## Current Limitations

- The model has not been independently clinically validated.
- Predictions depend on the quality and representativeness of the training data.
- Several input parameters require professional clinical examinations.
- Incorrect or incomplete input values may produce unreliable predictions.
- The application does not predict the timing or probability of future heart attacks or strokes.
- Model training and evaluation code are not currently included in the repository.

## Medical Disclaimer

This project is developed exclusively for educational, research and machine learning demonstration purposes.

The application is not a clinically validated medical device and must not be used as a substitute for professional medical advice, diagnosis or treatment.

Predictions generated by the model should not be used to make medical decisions.

## Author

**Abhinav Gupta**

## Acknowledgements

- Kaggle and the contributors of the Heart Failure Prediction Dataset.
- UCI Machine Learning Repository.
- Scikit-learn open-source community.
- Streamlit open-source community.
- Python and Pandas developer communities.

---

If you find this project useful, consider giving the repository a star.
