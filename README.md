# Project Title: Heart Disease Prediction using Machine Learning

## Project Description
This project predicts the likelihood of heart disease based on medical features such as age, cholesterol, blood pressure, and more. 
It applies machine learning algorithms to analyze patterns in clinical data and provide accurate predictions that can assist 
health professionals in early diagnosis.

## Features
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Outlier detection and removal (IQR method)
- Feature scaling and encoding
- Multiple ML models: Logistic Regression, Decision Tree, Random Forest, Naive Bayes
- Model comparison using accuracy scores
- Visualization using Matplotlib and Seaborn
- Final prediction system

## Dataset
The dataset contains 918 patient records with the following attributes:
- Age
- Sex
- ChestPainType
- RestingBP
- Cholesterol
- FastingBS
- RestingECG
- MaxHR
- ExerciseAngina
- Oldpeak
- ST_Slope
- HeartDisease (target)

Source: [Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)

## Workflow
1. Importing required libraries
2. Loading the dataset
3. Exploratory Data Analysis (EDA)
4. Handling missing values
5. Outlier removal using IQR
6. Feature encoding and scaling
7. Splitting dataset (Train/Test)
8. Model training
9. Model evaluation
10. Accuracy comparison and visualization
11. Final model selection
12. Prediction on new input

## Machine Learning Models
- Logistic Regression
- Decision Tree (Entropy & Gini)
- Random Forest Classifier
- Naive Bayes

## Results
| Model                   | Accuracy(%) |
|-------------------------|-------------|
| Logistic Regression     |   84.40     |
| Decision Tree (Entropy) |   82.27     |
| Random Forest           |   85.82     |
| Naive Bayes             |   83.69     |

**Best Model: Random Forest**

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab


## Future Improvements
- Deploy using Streamlit
- Hyperparameter tuning
- Add Deep Learning model
- Improve UI for predictions

## Author
Md. Nissan Ali
