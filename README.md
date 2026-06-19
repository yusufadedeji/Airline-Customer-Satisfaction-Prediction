# Logistic Regression – Airline Customer Satisfaction Prediction

## Project Overview

This project uses machine learning to predict airline passenger satisfaction based on customer survey data. A Logistic Regression classification model was developed to identify factors that influence whether a passenger is likely to be satisfied or dissatisfied.

The project demonstrates data preprocessing, feature encoding, model training, evaluation using classification metrics, and interpretation of model results for business decision-making.

---

## Dataset

The dataset contains airline passenger feedback and flight-related information, including:

- Passenger demographics (Age, Customer Type)
- Travel information (Type of Travel, Class, Flight Distance)
- Service ratings (Seat comfort, Inflight entertainment, Online support, etc.)
- Operational factors (Departure and Arrival delays)
- Target variable: **Satisfaction** (Satisfied / Dissatisfied)

---

## Data Preprocessing

The following preprocessing steps were performed:

- Removed missing values from the dataset
- Encoded the target variable using Label Encoding
- Converted categorical features into numerical format using One-Hot Encoding
- Standardized numerical features using Standard Scaling
- Split the dataset into training and testing sets for model evaluation

---

## Model Development

A Binomial Logistic Regression model was trained to predict the probability of passenger satisfaction.

The model learns relationships between passenger experience factors and satisfaction outcomes, allowing the airline to identify important drivers of customer experience.

---

## Model Evaluation

The model performance was evaluated using:

- Accuracy (0.83)
- Precision (0.84)
- Recall (0.85)
- Confusion Matrix
- Classification Report

Precision and recall were used alongside accuracy to provide a better understanding of the model's ability to correctly identify satisfied and dissatisfied passengers.

---

## Key Findings

The coefficient analysis showed that the strongest positive predictors of passenger satisfaction were:

- Inflight entertainment
- On-board service
- Seat comfort
- Check-in service
- Ease of online booking

These factors suggest that improving onboard experience, passenger comfort, and digital services can significantly improve customer satisfaction.

---

## Business Recommendations

Based on model insights, the airline can improve customer satisfaction by:

- Investing in better inflight entertainment systems
- Improving onboard service quality through staff training
- Enhancing seating comfort and cabin experience
- Improving online booking and check-in processes
- Using predictions to identify dissatisfied passengers and provide targeted service recovery

---

## Limitations and Future Improvements

The model assumes a linear relationship between predictors and satisfaction, so it may not capture complex interactions between variables. Future improvements could include testing advanced machine learning algorithms, retraining the model with new passenger data, and deploying the model into airline customer service systems for real-time satisfaction prediction.

---

## Tools Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
