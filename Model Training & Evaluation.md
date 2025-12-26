# Model Training & Evaluation

## Model Selection

Both models were chosen because they're relatively simple
to implement, and good for the requirements.

Both models were trained on the real data first, then the new fake data.

## Training Process

- **Train/Test Split:** 80% training, 20% testing (`random_state=55`)
- **Scaling:** `StandardScaler()` applied to classification and
regression separately.

## Real Data Evaluation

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

## Fake Data Evaluation

### Fake Classification Results

```txt
CLASSIFICATION MODEL (FAKE DATA): Predict Performance Improvement
--------------------------------------------------
Model Accuracy: 0.7671875

 Classification Report: 
                precision    recall  f1-score   support

No Improvement       0.73      0.90      0.81       449
  Improvement!       0.82      0.58      0.68       351

      accuracy                           0.76       800
     macro avg       0.78      0.74      0.75       800
  weighted avg       0.77      0.76      0.75       800


 Confusion Matrix: 
[[405  44]
 [147 204]]
```

This is an improvement, making the data more balanced raised the accuracy
from 0.72 to 0.76. The shift isn't huge, but it's a sign that more
transformations like this could result in an actually good dataset.

### Fake Regression Results

```txt
REGRESSION MODEL (FAKE DATA): Predict Rhythm Precision (%)
--------------------------------------------------
Training R^2 Score: 0.7369896510928293
Test R^2 Score: 0.7315272912807466
Mean Absolute Error: 2.9519057083199387
RMSE: 3.4021015602836
```

Just like the fake classification results, these saw a small improvement.
This model was already good, but now it's just a little bit better.

## Fake vs. Real Data Comparison

CLASSIFICATION MODELS

Real Data:

- Training samples: 2400
- Test samples: 600
- Training Accuracy: 0.7238
- Test Accuracy: 0.7333

Fake Data:

- Training samples: 3200
- Test samples: 800
- Training Accuracy: 0.7672
- Test Accuracy: 0.7612

---

REGRESSION MODELS

Real Data:

- Training samples: 2400
- Test samples: 600
- Training $R^2$ Score: 0.7460
- Test $R^2$ Score: 0.7433
- Test RMSE: 3.4623

Fake Data:

- Training samples: 3200
- Test samples: 800
- Training $R^2$ Score: 0.7370
- Test $R^2$ Score: 0.7315
- Test RMSE: 3.4021

In summary, the fake data definitely helped the models be more accurate.
However, it's clear that much more of this fake data is necessary to
make model training feasible for classification.
