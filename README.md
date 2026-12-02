<p align="center">
  <img src="banner.svg" width="100%" alt="Customer Churn Prediction — comparing classification models for customer retention" />
</p>

# Customer Churn Prediction

Comparing classification models to identify customers who are likely to leave, using a telecom-style churn dataset.

## Dataset

`customer_churn_data.xlsx` — **5,880 customer records** with usage, contract and billing features.

## Approach

- Exploratory data analysis and encoding of categorical features
- Baseline model with `DummyClassifier`
- Logistic Regression, Decision Tree and Random Forest
- `class_weight="balanced"` to handle class imbalance
- Evaluation with accuracy, confusion matrix and classification report
- Best model saved as `Telecom_Churn_Prediction_Model.pkl`

## Files

| File | Description |
|---|---|
| `customer_churn_data.ipynb` | Main notebook |
| `customer_churn_data.xlsx` | Dataset |
| `Telecom_Churn_Prediction_Model.pkl` | Trained model |

## Requirements

```bash
pip install pandas numpy scikit-learn matplotlib openpyxl jupyter
```

## Run

```bash
jupyter notebook customer_churn_data.ipynb
```

## Author

**Muhammad Adil** — AI & Data Science, SZABIST ZABTech, Karachi
[GitHub](https://github.com/adilkhattak42201-del) · [LinkedIn](https://www.linkedin.com/in/muhammad-adil-744b2a35a/) · [Email](mailto:adilkhattak42201@gmail.com)
