# Customer Churn Prediction Using Machine Learning

## Project Overview
This project uses machine learning algorithms to predict customer churn. It analyzes customer information and identifies customers who may leave a telecommunications company.

## Dataset
- Dataset: IBM Telco Customer Churn
- Records: 7,043
- Problem Type: Binary Classification
- Target Variable: Churn

## Machine Learning Models
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Data Preprocessing
- Missing value handling
- Duplicate removal
- One-Hot Encoding
- Feature Scaling
- Train-Test Split (80:20)

## Model Evaluation
The models are evaluated using:
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Hyperparameter Tuning
GridSearchCV is used to optimize the Random Forest classifier.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Project Structure
- Customer_Churn_Prediction.ipynb
- dataset/
- graphs/
- project_report.pdf
- requirements.txt

## How to Run
1. Download or clone this repository.
2. Install the required libraries using `pip install -r requirements.txt`.
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Upload the dataset.
5. Run the notebook cells in order.

## Conclusion
This project demonstrates the use of machine learning for customer churn prediction through model development, evaluation, comparison, and hyperparameter tuning.
