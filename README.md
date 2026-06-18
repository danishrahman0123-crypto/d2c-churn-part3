**D2C Customer Churn Prediction Model**



**Project Overview**



This project predicts whether a customer will churn within the next 60 days using customer profile, transaction, support, and engagement features.



The objective is to help the business proactively identify customers at risk of churn and support retention campaigns.



**Dataset**



Source: `rfm\_modeling\_snapshot.csv`



Total Customers: 2400



Target Variable:



\* `churn\_next\_60d`



&#x20; \* 1 = Churn

&#x20; \* 0 = Retained



Data Split:



\* Train: 1728

\* Validation: 336

\* Test: 336



**Models Evaluated**



**Logistic Regression**



Accuracy: 0.8095



Precision: 0.8120



Recall: 0.7347



F1 Score: 0.7714



ROC-AUC: 0.8833



**Random Forest**



Accuracy: 0.7917



Precision: 0.7852



Recall: 0.7211



F1 Score: 0.7518



ROC-AUC: 0.8722



**Final Model**



The Logistic Regression model was selected because it outperformed Random Forest across all major evaluation metrics.



**Repository Contents**



\* churn\_model.ipynb

\* model.pkl

\* metrics.json

\* error\_analysis.md

\* model\_card.md

\* requirements.txt



**Installation**





pip install -r requirements.txt





**Running the Notebook**



Open:





churn\_model.ipynb





Run all cells sequentially.



**Outputs**



The notebook generates:



\* Trained churn model

\* Validation metrics

\* Confusion matrix

\* Feature analysis

\* Saved model artifact



