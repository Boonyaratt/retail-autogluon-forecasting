# Retail sales with AutoGluon

Does the model chosen on a seven-day validation window hold up when the actual sales arrive?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## Forecast error across two periods

**Validation WAPE 0.3480** on the seven-day model-selection horizon (cell 10). **Ground-truth WAPE 0.3898** against test_ground_truth.csv (cell 12). WAPE divides total absolute error by total absolute observed sales. AutoGluon displays the validation score with a minus sign because it maximizes scores.

## How it works

I forecast daily sales for store–product pairs. The project data folder supplies sales history, a submission template and a separate ground-truth file for scoring the forecast.

The notebook aligns each store-product series to the same daily calendar. AutoGluon compares forecasting models on its validation window and selects RecursiveTabular. The last cell aligns predictions with the separate ground-truth file.

```mermaid
flowchart TD
    n0["Store-product history"]
    n1["Complete daily grid"]
    n2["AutoGluon model selection"]
    n3["Forecast daily sales"]
    n4["Compare with recorded sales"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
```

## Run the project

Provide Train Set 100 Missing 15 (1).csv, test_submission.csv and test_ground_truth.csv at the paths in cell 6. Run timeline alignment, model selection and prediction before scoring the held-out period.

[Main notebook](notebooks/main.ipynb)

Archived source: `Copy of Retail-Forecasting.ipynb`. Cell numbers refer to the saved notebook order.

## Sources

- [Dataset folder](https://drive.google.com/drive/u/0/folders/19xvKD9EfI1vVu9FSVNoaC9uzzrZ7E-l2)
