Error Analysis

Overview

The final churn prediction model was evaluated using the validation dataset. The selected model was Logistic Regression because it achieved better overall performance than the Random Forest model across multiple evaluation metrics.

Validation Metrics

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 0.8095 |
| Precision | 0.8120 |
| Recall    | 0.7347 |
| F1 Score  | 0.7714 |
| ROC-AUC   | 0.8833 |

Confusion Matrix

| Actual / Predicted | Retained (0) | Churn (1) |
| ------------------ | ------------ | --------- |
| Retained (0)       | 164          | 25        |
| Churn (1)          | 39           | 108       |

False Positive Analysis

False positives represent customers who were predicted to churn but actually remained active.

Total False Positives: 25

Business Impact


* Retention offers may be sent to customers who would have stayed anyway.
* Marketing costs increase slightly due to unnecessary interventions.
* Customer relationships are generally not harmed because retention campaigns often provide positive incentives.

Risk Assessment

False positives are considered a manageable business cost because they typically result in additional marketing spend rather than customer loss.

False Negative Analysis


False negatives represent customers who were predicted to remain active but actually churned.

Total False Negatives: 39

Business Impact

* High-risk customers are not targeted by retention campaigns.
* Potential future revenue is lost.
* Customer lifetime value decreases.
* Churn prevention opportunities are missed.

Risk Assessment

False negatives are more costly than false positives because they represent customers who leave the business without receiving retention efforts.

Error Trade-Off

The model demonstrates a balanced trade-off between precision and recall. Precision above 81% indicates that most customers predicted as churners are genuinely at risk. Recall above 73% indicates that the model successfully identifies a large proportion of actual churners.

Given the business objective of reducing customer churn, future improvements should focus on reducing false negatives while maintaining acceptable precision.

Potential Improvements

Future versions of the model could be improved by:

1. Incorporating campaign response history.
2. Adding customer-level trend features over time.
3. Testing Gradient Boosting or XGBoost models.
4. Optimizing the classification threshold based on retention campaign costs.
5. Monitoring model performance regularly and retraining when customer behavior changes.

Conclusion

The Logistic Regression model achieved strong validation performance with an ROC-AUC score of 0.8833 and balanced precision-recall behavior. While some churners are still missed, the model provides a practical and interpretable solution for identifying customers at risk of churn and supporting retention decisions.

