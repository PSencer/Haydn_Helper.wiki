# Model Training & Evaluation

## Model Selection

Both models were chosen because they're relatively simple
to implement, and good for the requirements.

## Training Process

As mentioned in [[feature-engineering]]:

- **Train/Test Split:** 80% training, 20% testing (`random_state=55`)
- **Scaling:** `StandardScaler()` applied to classification and
regression separately.
- **Hyperparameters:** TBD

## Evaluation

### Classification Results

```txt
CLASSIFICATION MODEL: Predict Performance Improvement
--------------------------------------------------
Model Accuracy: 0.72375

 Classification Report: 
                precision    recall  f1-score   support

No Improvement       0.74      0.99      0.85       444
  Improvement!       0.00      0.00      0.00       156

      accuracy                           0.73       600
     macro avg       0.37      0.50      0.42       600
  weighted avg       0.55      0.73      0.63       600


 Confusion Matrix: 
[[440   4]
 [156   0]]
```

Very very bad, it seems the data is not balanced.
There's an overwhelming majority of Performance Improvement = 0.

- 72% -> No improvement
- 28% -> Improvement

### Regression Results

```txt
REGRESSION MODEL: Predict Rhythm Precision (%)
--------------------------------------------------
Training R^2 Score: 0.7460457218149199
Test R^2 Score: 0.7433311663519067
Mean Absolute Error: 3.04381601841288
RMSE: 3.462326312417427
```

This one however, is just fine.

- Average predictions are only off by ~3%.
- Training and Testing scores are almost equal -> no overfitting
