# Data Transformation

This page documents all transformations applied to convert raw data into
training-ready features.

## Categorical Encoding

### 1. Label Encoding (Ordinal Categories)

| Original Value | Encoded Value |
|----------------|---------------|
| "Beginner" | 0 |
| "Intermediate" | 1 |
| "Advanced" | 2 |

| Original Value | Encoded Value |
|----------------|---------------|
| "Needs improvement" | 0 |
| "Challenging!" | 1 |
| "Good progress" | 2 |
| "Great session!" | 3 |

### 2. One-Hot Encoding (Nominal Categories)

The original "Song/Exercise ID" column containing song names was transformed into 4 binary columns:

| Original Value | New Value |
|----------------|---------------------|
| Song/Exercise ID | song_Song A (bool)<br>song_Song B (bool)<br>song_Song C (bool)<br>song_Song D (bool) |

For example, new values would look like this:

- Row with "Song A" → `[True, False, False, False]`

Songs don't have an ordinal relationship (Song D isn't
"greater than" Song B). One-hot encoding prevents the model from assuming
false numerical relationships.

## Feature Engineering: Challenge Indicators

To make the model understand the specific problem that the user is facing,
I created 6 "challenges" based on performance indicator columns:

| Challenge Feature | Calculation Method | Threshold |
|------------------|-------------------|-----------|
| challenge_error | Error Rate > mean | 4.3% |
| challenge_accuracy | Accuracy Score < mean | 84.77% |
| challenge_rhythm | Rhythm Precision < mean | 89.52% |
| challenge_correction | Time to Correct > mean | 11.47 s |
| challenge_tempo | (Speed for song > target) AND (Error Rate > threshold) | Song-dependent |
| challenge_muscle_memory | (Rhythm Precision < threshold) AND (Time to Correct > threshold) | Combined metrics |

These features help the system identify **what** a user is struggling with,
not just that they're struggling. This enables targeted recommendations.

## Feature Scaling

All numerical features were scaled using scikit-learn's `StandardScaler`.

**Formula**:

```python
X_scaled = (X - mean(X)) / std(X)
```

Separate scalers were trained for classification and regression models:

- `classification_scaler.joblib`: Includes all features
- `regression_scaler.joblib`: Excludes Rhythm Precision (%) since it's the target

## Train-Test Split

**Split Ratio**: 80% training, 20% testing

- Training set: 2,400 sessions
- Test set: 600 sessions
- `random_state=55`

## Final Feature Sets

### Classification Model

**Features:**

1. Error Rate
2. Accuracy Score (%)
3. Rhythm Precision (%)
4. Speed (BPM)
5. Time to Correct Mistakes (s)
6. Repetition Rate
7. Practice Time (mins)
8. Session Duration (mins)
9. User Engagement (sessions/week)
10. Real-Time Feedback Received
11. Adaptive Learning Path Adjustments
12. skill_level_encoded
13. feedback_encoded
14. song_Song A
15. song_Song B
16. song_Song C
17. song_Song D
18. challenge_error
19. challenge_accuracy
20. challenge_rhythm
21. challenge_correction
22. challenge_tempo
23. challenge_muscle_memory

**Target:** Performance Improvement

### Regression Model

**Features:** Same as classification, but without Rhythm Precision.

**Target:** Rhythm Precision (%) (continuous: 78.0 - 100.0)
