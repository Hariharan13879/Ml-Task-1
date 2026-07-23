# Customer Churn Prediction using Machine Learning

## 📌 Project Overview
This project predicts whether a customer is likely to leave (churn) a bank using a Machine Learning model. The dataset is preprocessed, encoded, and used to train a Random Forest Classifier for customer churn prediction.

## 🚀 Features
- Data preprocessing
- Label Encoding for categorical data
- One-Hot Encoding for geographical data
- Train-Test Split
- Random Forest Classification
- Model accuracy evaluation

## 📂 Dataset
The project uses the **Churn_Modelling.csv** dataset.

Dataset includes customer information such as:
- Credit Score
- Geography
- Gender
- Age
- Tenure
- Balance
- Number of Products
- Has Credit Card
- Is Active Member
- Estimated Salary
- Exited (Target Variable)

## 🛠️ Technologies Used
- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

## 📚 Machine Learning Workflow
1. Import required libraries.
2. Load the dataset.
3. Remove unnecessary columns:
   - RowNumber
   - CustomerId
   - Surname
4. Encode categorical variables.
5. Apply One-Hot Encoding to Geography.
6. Split data into training and testing sets.
7. Train a Random Forest Classifier.
8. Predict customer churn.
9. Evaluate model accuracy.

## 📊 Model
- **Algorithm:** Random Forest Classifier

## 📈 Evaluation
The model performance is measured using:
- Accuracy Score

## ▶️ How to Run
1. Clone this repository.
2. Install the required libraries:
   ```bash
   pip install pandas scikit-learn
   ```
3. Place the `Churn_Modelling.csv` dataset in the project folder.
4. Open `Machinelearning.ipynb`.
5. Run all notebook cells.

## 📁 Project Structure
```
├── Machinelearning.ipynb
├── Churn_Modelling.csv
└── README.md
```

## 🎯 Future Improvements
- Hyperparameter tuning
- Feature engineering
- Cross-validation
- Compare multiple machine learning algorithms
- Deploy the model as a web application

## 👨‍💻 Author
**Hari Haran G**

GitHub: https://github.com/Hariharan13879
