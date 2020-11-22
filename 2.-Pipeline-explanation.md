A walkthrough of the start-to-end script logic


## 1. The entire pipeline

[[https://github.com/rianashwin/Forecasting-SPDR-Gold-Trust-ETF-Prices--PRD-/blob/main/IMAGES/Pipeline%20explanation%20pt1.png]]


## 2. Run preprocessing and modelling

1. Load data
2. Remove missing values, and select from time-stamp t=2000 onwards. Refer to EDA script for explanation.
3. Create a placholder for test features (important step because we shift our target)
4. Isolate test data (last 90 timestamps) from training and validation data (all but last 90)
5. Using training and validation data only, fit polynomials graphs and detrend each feature, retaining residuals. Based on residuals, remove outliers (from training and validation set only).
6. For entire dataset, calculated returns vs simple and exponential moving averages (of different windows).
7. Scale data to between 0 and 1, fitting on training data, and transforming test data
8. For each forecasting horizon between 1 and 90:

   8.1. Shift data to have target of t=+forecasting horizon

   8.2. Using training and validation data, run feature selection using spearman correlation

   8.3. If we are in debug mode, we can plot the correlation heatmaps as well as scatter plots of features vs target. Otherwise, skip this step.

   8.4. Using key features, we split our data training data into train and validation sets.

   8.5. Then, train various models and evaluate against the validation set. We loop through various models, and select the model which has most favourable error.

   8.6. Using selected model, we predict SPDR Gold ETF prices at timestamp of t=+forecasting horizon.

9. Once done, save all results to a csv file.
