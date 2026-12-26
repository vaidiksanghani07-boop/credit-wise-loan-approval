# CreditWise: Intelligent Loan Approval System

Predicts whether a loan application will be approved, comparing three classification models.

## Workflow

1. Fill missing values (mean for numeric columns, most frequent value for text columns).
2. Explore the data with pie, bar, histogram and box plots.
3. Drop `Applicant_ID` and encode text columns (label and one-hot encoding).
4. Check correlations with a heatmap.
5. Split into 80% train and 20% test, then apply `StandardScaler`.
6. Train and compare Logistic Regression, KNN (k=5) and Gaussian Naive Bayes.

## Results (test set: 200 applications)

| Model | Precision | Recall | F1 | Accuracy |
|---|---|---|---|---|
| Logistic Regression | 0.783 | 0.770 | 0.777 | 0.865 |
| KNN | 0.627 | 0.525 | 0.571 | 0.760 |
| Naive Bayes | 0.804 | 0.738 | 0.769 | 0.865 |

**Conclusion:** Naive Bayes has the highest precision (fewest wrong approvals), so it suits a lender who wants to limit risk. Logistic Regression has the best F1 score and recall.

## Setup

```bash
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Open `credit_wise.ipynb` and click **Run All**.

## Output

![Model results](screenshots/output.png)