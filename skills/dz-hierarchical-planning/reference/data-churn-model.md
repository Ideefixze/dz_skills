# Example 3 — Data Science: Churn prediction model

## Initialization (interview)

User:

> Build a model to predict which users will churn.

You:

> 1. What data can you give me? A) event logs only B) user profile + billing C) user profile + billing + support tickets
> 2. What prediction horizon matters? A) 7 days B) 30 days C) 90 days
> 3. What is the churn definition? A) no login for 30 days B) subscription cancelled C) either
> 4. What will the team do with the predictions? A) send retention emails to top-risk users B) dashboards only C) A + an API endpoint for the CRM
> 5. Do you have historical labels for churned users? A) yes, 2 years B) yes, 6 months C) no

User:

> 1. C
> 2. B
> 3. B
> 4. C
> 5. A

## 1. Determine — the end goal

> 1. A trained, evaluated 30-day subscription-cancellation churn model using user profile, billing, and support ticket data (2 years of labels), plus a risk-scoring API endpoint the CRM can call and a short model card for the team.

## 2. Split + 3. Visualize — level 1

> 1. Deliver a trained and evaluated 30-day churn model with a risk-scoring API endpoint for the CRM and a model card, using profile, billing, and support ticket data with 2 years of labels.
> 1.1 Prepare the data
> 1.2 Build the model
> 1.3 Evaluate and explain the model
> 1.4 Serve predictions via API
> 1.5 Document the model

## 3. Visualize — level 2

> ...
> 1.1 Prepare the data
> 1.1.1 Load profile, billing, and ticket tables and document their columns
> 1.1.2 Define the 30-day cancellation label per user
> 1.1.3 Build the feature table
> 1.1.4 Check label leakage and split train/validation/test by time
> 1.2 Build the model
> 1.2.1 Train a baseline logistic regression
> 1.2.2 Train gradient boosting (XGBoost or LightGBM)
> 1.2.3 Tune hyperparameters on the validation set
> 1.3 Evaluate and explain the model
> 1.3.1 Compute AUC, precision@10%, calibration on the test set
> 1.3.2 Compute feature importance and write down the top 5 drivers
> 1.4 Serve predictions via API
> 1.4.1 Package the model with a preprocessing pipeline
> 1.4.2 Implement the `POST /predict` endpoint with input validation
> 1.4.3 Test the endpoint with sample users
> 1.5 Document the model
> 1.5.1 Write `model_card.md` (data, label, metrics, drivers, limits)
> 1.5.2 Write the deployment and retraining notes

## 3. Visualize — level 3

> ...
> 1.1.1 Load profile, billing, and ticket tables and document their columns
> 1.1.1.1 Connect to the warehouse and profile row counts and dtypes
> 1.1.1.2 Write a data dictionary for all columns used
> 1.1.2 Define the 30-day cancellation label per user
> 1.1.2.1 Inspect subscription events and cancel dates
> 1.1.2.2 Create the label per user per snapshot date
> 1.1.3 Build the feature table
> 1.1.3.1 Aggregate recency, frequency, and spend features
> 1.1.3.2 Compute ticket count, sentiment, and escalation features
> 1.1.4 Check label leakage and split train/validation/test by time
> 1.1.4.1 Drop features correlated with future spend or cancellation
> 1.1.4.2 Split train/validation/test by snapshot dates
> 1.2.1 Train a baseline logistic regression
> 1.2.1.1 Set up preprocessing (scaling, encoding) and cross-validation
> 1.2.1.2 Fit and record baseline metrics
> 1.2.2 Train gradient boosting (XGBoost or LightGBM)
> 1.2.2.1 Prepare numeric/categorical handling and early stopping
> 1.2.2.2 Fit the model and compare with the baseline
> 1.2.3 Tune hyperparameters on the validation set
> 1.2.3.1 Run the hyperparameter search
> 1.2.3.2 Pick the best params and retrain the candidate
> 1.3.1 Compute AUC, precision@10%, calibration on the test set
> 1.3.1.1 Score the test set and compute the metrics
> 1.3.1.2 Plot the calibration curve and lift chart
> 1.3.2 Compute feature importance and write down the top 5 drivers
> 1.3.2.1 Compute SHAP or permutation importance
> 1.3.2.2 Translate the top 5 into plain-language drivers
> 1.4.1 Package the model with a preprocessing pipeline
> 1.4.1.1 Serialize the pipeline and record the model version
> 1.4.1.2 Write a loader with input schema validation
> 1.4.2 Implement the `POST /predict` endpoint with input validation
> 1.4.2.1 Build the endpoint handler and request schema
> 1.4.2.2 Return risk score and top contributing features
> 1.4.3 Test the endpoint with sample users
> 1.4.3.1 Test valid and invalid payloads
> 1.4.3.2 Compare endpoint output with batch scoring
> 1.5.1 Write `model_card.md` (data, label, metrics, drivers, limits)
> 1.5.1.1 Document data, label, metrics, drivers, and limits
> 1.5.1.2 Add usage and fairness notes
> 1.5.2 Write the deployment and retraining notes
> 1.5.2.1 Document deploy steps and monitoring metrics
> 1.5.2.2 Define the retraining trigger and schedule

## 4. Visualize — level 4

> ...
> 1.1.1.1 Connect to the warehouse and profile row counts and dtypes — list tables, row counts, null rates
> 1.1.1.2 Write a data dictionary for all columns used — one line per column with type and meaning
> 1.1.2.1 Inspect subscription events and cancel dates — validate cancel timestamps and plan changes
> 1.1.2.2 Create the label per user per snapshot date — label = cancel within next 30 days
> 1.1.3.1 Aggregate recency, frequency, and spend features — logins, last active, plan, MRR, tenure
> 1.1.3.2 Compute ticket count, sentiment, and escalation features — tickets last 90d, sentiment score, escalations
> 1.1.4.1 Drop features correlated with future spend or cancellation — check correlations and post-label fields
> 1.1.4.2 Split train/validation/test by snapshot dates — time-ordered split, no future leakage
> 1.2.1.1 Set up preprocessing and cross-validation — impute, scale, one-hot encode, stratified CV
> 1.2.1.2 Fit and record baseline metrics — train logistic regression, save AUC and precision@10%
> 1.2.2.1 Prepare numeric/categorical handling and early stopping — native categorical support or target encoding
> 1.2.2.2 Fit the model and compare with the baseline — train XGBoost, print metric comparison
> 1.2.3.1 Run the hyperparameter search — search depth, learning rate, subsample on validation
> 1.2.3.2 Pick the best params and retrain the candidate — retrain on train+val, freeze config
> 1.3.1.1 Score the test set and compute the metrics — AUC, precision@10%, recall@10%
> 1.3.1.2 Plot the calibration curve and lift chart — save plots to reports folder
> 1.3.2.1 Compute SHAP or permutation importance — average absolute SHAP per feature
> 1.3.2.2 Translate the top 5 into plain-language drivers — e.g. "fewer logins in last 14 days raises risk"
> 1.4.1.1 Serialize the pipeline and record the model version — save artifact with hash and version tag
> 1.4.1.2 Write a loader with input schema validation — reject missing or mistyped fields
> 1.4.2.1 Build the endpoint handler and request schema — FastAPI route with pydantic model
> 1.4.2.2 Return risk score and top contributing features — score 0–1 plus 3 driver strings
> 1.4.3.1 Test valid and invalid payloads — assert 200 on valid, 422 on invalid
> 1.4.3.2 Compare endpoint output with batch scoring — same user scores match within tolerance
> 1.5.1.1 Document data, label, metrics, drivers, and limits — fill all model card sections
> 1.5.1.2 Add usage and fairness notes — intended use, out-of-scope use, bias checks
> 1.5.2.1 Document deploy steps and monitoring metrics — env vars, endpoint URL, AUC drift, score distribution
> 1.5.2.2 Define the retraining trigger and schedule — monthly retrain or AUC drop >0.05

## 5. Repeat — smallest units

Level 4 is the smallest unit for every branch.

## 6. Execution plan

> Step 1 (parallel): 1.1.1.1, 1.1.2.1
> Step 2 (parallel): 1.1.1.2, 1.1.2.2
> Step 3 (parallel): 1.1.3.1, 1.1.3.2
> Step 4: 1.1.4.1
> Step 5: 1.1.4.2
> Step 6 (parallel): 1.2.1.1, 1.2.2.1
> Step 7 (parallel): 1.2.1.2, 1.2.2.2
> Step 8: 1.2.3.1
> Step 9: 1.2.3.2
> Step 10 (parallel): 1.3.1.1, 1.3.2.1
> Step 11 (parallel): 1.3.1.2, 1.3.2.2
> Step 12 (parallel): 1.4.1.1, 1.5.1.1, 1.5.2.1
> Step 13 (parallel): 1.4.1.2, 1.5.1.2, 1.5.2.2
> Step 14: 1.4.2.1
> Step 15: 1.4.2.2
> Step 16 (parallel): 1.4.3.1, 1.4.3.2
