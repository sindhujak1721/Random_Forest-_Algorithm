# Random Forest Algorithm – Titanic Survival Prediction

## 📌 Project Overview
This project uses the **Random Forest Classification Algorithm** to predict whether a passenger survived the Titanic disaster based on passenger details.

The model is trained using the Titanic dataset and evaluated using accuracy and a classification report.

## 🎯 Objectives
- Understand the Random Forest Classification Algorithm.
- Load and preprocess the Titanic dataset.
- Train a machine learning model.
- Predict passenger survival.
- Evaluate model performance.

## 🛠️ Technologies Used
- Python
- Pandas
- Scikit-learn
- Google Colab

## 📂 Dataset
**Titanic Dataset**

Dataset URL:
https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

The dataset contains passenger information, including:
- Passenger Class (Pclass)
- Sex
- Age
- Number of Siblings/Spouses (SibSp)
- Number of Parents/Children (Parch)
- Fare
- Survival Status (Survived)

## ⚙️ Algorithm
**Random Forest Classifier**

Random Forest is a supervised machine learning algorithm that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

## 🔄 Project Workflow
1. Import the required Python libraries.
2. Load the Titanic dataset.
3. Remove rows with missing survival values.
4. Select features and target variables.
5. Encode the Sex column into numerical values.
6. Fill missing Age values using the median.
7. Split the dataset into training and testing sets.
8. Train the Random Forest Classifier.
9. Predict passenger survival.
10. Evaluate the model using accuracy and a classification report.
11. Display a sample passenger's predicted survival status.

## 🚀 How to Run

### Step 1: Install Dependencies
```bash
pip install pandas scikit-learn
```

### Step 2: Run the Python File
```bash
python randomforestalgorithm.py
```

Or upload the Python file to Google Colab and run the cells.

## 📊 Output
The program displays:
- Model Accuracy
- Classification Report
- Sample Passenger Details
- Predicted Survival Status

Prediction examples:
- Survived
- Did Not Survive

## 📚 Learning Outcomes
- Understanding Random Forest Classification
- Data preprocessing and feature selection
- Training and testing machine learning models
- Evaluating classification performance
- Making predictions using trained models

## 👩‍💻 Author
Sindhuja K.
