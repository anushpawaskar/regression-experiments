# Polynomial regression: bias, overfitting and model testing

Simulation experiments on the regression model `y = f(x) + noise`, fitting polynomials of degree 1 to 10.

## What the notebook does

| Step | What it does |
|---|---|
| 0 | Settings and helper functions |
| 1 | Simulate data from a linear population model |
| 2 | Scatter plots for different noise levels (sigma) |
| 3 | Fit polynomials of degree 1 to 10 and compute the MSE |
| 4 | Repeat Steps 1 to 3 a thousand times |
| 5 | Model testing with a 70/30 train/test split |
| 6 | Repeat the random split 50 times on one data set |
| 7 | Plot training and testing MSE together |
| 8 | Repeat with a moderately non-linear true function |
| 9 | Repeat with a highly non-linear true function |
| 10 | Bias of the polynomial estimator, `E[fhat_p(x)] - f(x)` |

## Main findings

* Training MSE always falls as the degree grows, so it cannot be used to choose the degree.
* For a linear truth, test MSE only rises with the degree (overfitting).
* For a non-linear truth, test MSE is U-shaped, and the best degree grows with how non-linear the truth is.
* Squared bias falls quickly as the degree increases. Variance grows, which makes test error rise again at high degree.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook regression_experiments.ipynb
```

Or open `regression_experiments.ipynb` in VS Code with the Jupyter extension and choose **Run All**.
All results use `np.random.seed(42)`, so the numbers are reproducible.
