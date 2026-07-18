\# Customer Churn Prediction using Machine Learning



\## Overview



Customer churn is a critical business challenge, as retaining existing customers is often more cost-effective than acquiring new ones. This project develops a machine learning model to predict whether a customer is likely to discontinue a company's services based on historical customer data.



The project demonstrates a complete end-to-end machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, and performance evaluation.



\---



\## Project Objective



The primary objective of this project is to build a predictive model that accurately identifies customers at risk of churning. The insights generated from this model can help businesses implement targeted retention strategies and improve customer satisfaction.



\---



\## Dataset



The dataset used in this project is publicly available on Kaggle:



\*\*Dataset:\*\* https://www.kaggle.com/datasets/shubh0799/churn-modelling



\### Features



\- Credit Score

\- Geography

\- Gender

\- Age

\- Tenure

\- Balance

\- Number of Products

\- Has Credit Card

\- Is Active Member

\- Estimated Salary



\### Target Variable



\*\*Exited\*\*



\- \*\*1\*\* – Customer Churned

\- \*\*0\*\* – Customer Retained



\---



\## Technology Stack



\- \*\*Programming Language:\*\* Python

\- \*\*Development Environment:\*\* Jupyter Notebook

\- \*\*Libraries:\*\*

&#x20; - Pandas

&#x20; - NumPy

&#x20; - Matplotlib

&#x20; - Seaborn

&#x20; - Scikit-learn



\---



\## Project Workflow



The project follows the standard machine learning pipeline:



1\. Data Collection

2\. Data Cleaning and Preprocessing

3\. Exploratory Data Analysis (EDA)

4\. Feature Engineering

5\. Feature Scaling

6\. Model Training

7\. Model Evaluation

8\. Performance Analysis



\---



\## Exploratory Data Analysis



EDA was performed to understand customer behavior and identify patterns associated with churn. Various visualizations were created to analyze relationships between customer attributes and the target variable.



Key analyses include:



\- Customer age distribution

\- Churn across different geographical regions

\- Gender-wise churn analysis

\- Balance distribution

\- Correlation between numerical features



\---



\## Machine Learning Model



A supervised machine learning classification model was trained to predict customer churn.



The model was evaluated using standard classification metrics, including:



\- Accuracy

\- Precision

\- Recall

\- F1-Score

\- Confusion Matrix



\---



\## Results



The trained model successfully predicts customer churn with strong classification performance.



\### Key Insights



\- Older customers are more likely to churn than younger customers.

\- Active members exhibit significantly lower churn rates.

\- Customers with fewer banking products tend to leave more frequently.

\- Customer engagement plays an important role in retention.



These insights can support data-driven business decisions and customer retention initiatives.



\---



\## Project Structure



```

Churn\_Modelling/

│

├── churn\_modelling.ipynb      # Complete machine learning workflow

├── README.md                  # Project documentation

└── dataset.csv                # Dataset (if included)

```



\---



\## Installation



\### Clone the repository



```bash

git clone https://github.com/Sangeethabarla/Churn\_Modelling.git

```



\### Navigate to the project directory



```bash

cd Churn\_Modelling

```



\### Install dependencies



```bash

pip install pandas numpy matplotlib seaborn scikit-learn jupyter

```



\### Launch Jupyter Notebook



```bash

jupyter notebook churn\_modelling.ipynb

```



\---



\## Future Enhancements



Potential improvements for this project include:



\- Compare multiple machine learning algorithms such as Random Forest, XGBoost, and Support Vector Machine.

\- Perform hyperparameter tuning to improve predictive performance.

\- Apply advanced feature engineering techniques.

\- Deploy the trained model using Flask or Streamlit.

\- Build an interactive dashboard for business users.

\- Automate the complete machine learning pipeline.



\---



\## Conclusion



This project demonstrates the practical application of machine learning in solving a real-world business problem. By leveraging historical customer data, the model identifies customers who are at risk of churning, enabling organizations to take proactive measures to improve customer retention.



The project covers the complete machine learning lifecycle—from data preprocessing and exploratory analysis to model development and evaluation—providing a strong foundation for understanding predictive analytics in customer relationship management.



\---



\## Skills Demonstrated



\- Machine Learning

\- Data Preprocessing

\- Exploratory Data Analysis (EDA)

\- Feature Engineering

\- Data Visualization

\- Classification

\- Model Evaluation

\- Python

\- Pandas

\- NumPy

\- Scikit-learn

\- Matplotlib

\- Seaborn



\---



\## Author



\*\*Tejas Sainadh Kumar\*\*



B.Tech in Artificial Intelligence \& Machine Learning



Passionate about applying Machine Learning and Data Science techniques to solve real-world problems.

