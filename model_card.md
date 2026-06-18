Model Card

Model Name

D2C Customer Churn Prediction Model

Version

Version 1.0

Business Objective

The objective of this model is to predict whether a customer is likely to churn within the next 60 days after the snapshot date. The model is intended to help marketing and customer retention teams identify customers at risk and prioritize retention efforts.

Dataset Information

Source

The model was trained using the provided `rfm_modeling_snapshot.csv` dataset.

Snapshot Date

2025-09-30

Target Variable

`churn_next_60d`

* 1 = Customer churned within the next 60 days.
* 0 = Customer remained active within the next 60 days.

Dataset Size

* Total Customers: 2400
* Training Set: 1728
* Validation Set: 336
* Test Set: 336

Features Used

The model uses customer profile, transaction, support, and engagement features available before the snapshot date.

Customer Attributes

* city_tier
* age_group
* acquisition_channel
* loyalty_tier
* preferred_category
* marketing_consent

Transaction Features

* recency_days
* frequency_180d
* monetary_180d
* return_rate_180d
* avg_discount_pct_180d
* avg_rating_180d
* category_diversity_180d

Support Features

* ticket_count_90d
* negative_ticket_rate_90d
* avg_resolution_hours_90d

Engagement Features

* sessions_30d
* product_views_30d
* cart_adds_30d
* wishlist_adds_30d
* abandoned_carts_30d
* email_opens_30d
* campaign_clicks_30d
* last_visit_days_ago

Models Evaluated

Baseline Model

Logistic Regression

Advanced Model

Random Forest Classifier

Model Selection

Both models were evaluated on the validation dataset.

Logistic Regression

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 0.8095 |
| Precision | 0.8120 |
| Recall    | 0.7347 |
| F1 Score  | 0.7714 |
| ROC-AUC   | 0.8833 |

Random Forest

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 0.7917 |
| Precision | 0.7852 |
| Recall    | 0.7211 |
| F1 Score  | 0.7518 |
| ROC-AUC   | 0.8722 |

Logistic Regression achieved better performance across all major evaluation metrics and was selected as the final production model.

Intended Use

This model should be used to:

* Identify customers at high risk of churn.
* Prioritize retention campaigns.
* Support customer relationship management decisions.
* Assist marketing teams in targeting retention offers.
Out of Scope Usage

This model should not be used to:

* Make pricing decisions.
* Deny customer services.
* Automatically remove customers.
* Make decisions without human review.

Limitations

* Customer behavior may change over time.
* Marketing campaigns after the snapshot date are not considered.
* Predictions are based on historical patterns and may not capture sudden behavioral changes.
* Model performance may decline if customer preferences shift significantly.

Ethical Considerations

* Predictions should support human decision-making rather than replace it.
* Model outputs should not be used for discriminatory treatment of customers.
* Customers should continue receiving fair access to products and services regardless of prediction outcomes.

Monitoring Plan

The following metrics should be monitored after deployment:

* Prediction distribution
* Churn rate changes
* Data drift
* Feature drift
* Precision and recall trends
* API response failures
* Business retention outcomes

Retraining Strategy

Retraining should be considered:

* Every quarter.
* When model performance drops significantly.
* When customer behavior changes substantially.
* When new data sources become available.

Conclusion

The final Logistic Regression model achieved strong predictive performance with a validation ROC-AUC score of 0.8833 and balanced precision-recall trade-offs. The model provides a practical and interpretable solution for supporting customer retention efforts in a D2C business environment.
