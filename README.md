# 🌸 IRIS Dataset Classification Using Logistic Regression  
**Data Collection from Snowflake Database**

## 📌 Project Overview
This project presents an end-to-end machine learning solution for classifying the IRIS flower dataset using the Logistic Regression algorithm, with data collected directly from a Snowflake cloud database. The objective is to demonstrate how cloud-based data warehousing can be effectively integrated with machine learning workflows for scalable and efficient classification tasks.

---

## ☁️ Data Collection from Snowflake
The IRIS dataset is stored in a Snowflake table and retrieved using SQL queries through a Python-based Snowflake connector. This approach reflects real-world industry practices where data is centrally stored in cloud data warehouses and accessed by analytics and machine learning systems.

---

## 🗂️ Dataset Description
The IRIS dataset contains 150 records representing three species of iris flowers:
- Setosa  
- Versicolor  
- Virginica  

### Features Used:
- Sepal Length  
- Sepal Width  
- Petal Length  
- Petal Width  

### Target Variable:
- Flower Species

---

## 🧠 Machine Learning Approach
- Data fetched from Snowflake is converted into a Pandas DataFrame  
- Preprocessing includes label encoding and feature scaling  
- The dataset is split into training and testing sets  
- A Logistic Regression classifier is trained for multiclass classification  
- Model performance is evaluated using standard classification metrics  

---

## 🔢 Logistic Regression Algorithm
Logistic Regression is a supervised learning algorithm commonly used for classification problems. It applies the sigmoid function to estimate class probabilities and uses a One-vs-Rest strategy to handle multiclass classification, making it suitable for the IRIS dataset.

---

## 📊 Evaluation Metrics
- Accuracy Score  
- Confusion Matrix  
- Classification Report  

---

## 🛠️ Tools & Technologies
- Python  
- Snowflake Cloud Data Warehouse  
- Scikit-learn  
- Pandas & NumPy  
- Snowflake Python Connector  

---

## 🎯 Key Outcomes
- Successful integration of Snowflake with a machine learning pipeline  
- Accurate classification of IRIS flower species  
- Practical understanding of cloud-based data retrieval for ML  
- Hands-on experience with supervised classification models  

---

## 🚀 Future Scope
- Integration of advanced classifiers such as SVM and Random Forest  
- Deployment as an interactive web application  
- Automated data ingestion pipelines from Snowflake  
- Model performance comparison and optimization  

---

## 📜 License
This project is developed strictly for academic and educational purposes.
