# Data Storage

## File Structure

The project has multiple versions of the dataset, starting from the initial
Kaggle version which is very synthetic, to the final version that has all
my changes.

```txt
/data
|-- personalized_piano_learning_dataset.csv    # Original synthetic data
|-- ppl_ADJUSTED.csv                           # First round of adjustments
|-- ppl_REAL.csv                               # Second round of adjustments
|-- ppl_REAL_REAL.csv                          # Third round of adjustments
|-- ppl_REAL_REAL_REAL.csv                     # Final realistic version (used for training)
|-- ppl_FAKE.csv                               # Final version with fake data (used for training)
```

## Rounds of Changes

### Original: personalized_piano_learning_dataset.csv

- **Size**: 3,000 rows × 31 columns
- **Source**: [Kaggle](https://www.kaggle.com/datasets/ziya07/personalized-piano-learning-dataset/data)
- **Author:** [ZIYA](https://www.kaggle.com/ziya07)

**Issues:**

- Perfect distributions with no natural variation
- Unrealistic correlations (e.g., feedback had zero impact on improvement)
- Inconsistent user attributes (User IDs had different ages/skills across sessions)
- Placeholder song names with no actual difficulty differences
- Integer-only values for continuous metrics

### Round 1: ppl_ADJUSTED.csv

**Changes applied:**

- Established realistic feedback-improvement correlations
- Set improvement probabilities based on feedback quality
- Fixed user skill levels to be consistent per user

**Result:** Feedback now meaningfully predicts improvement rates.

### Round 2: ppl_REAL.csv

**Changes applied:**

- Injected controlled noise into continuous variables
- Set realistic min/max boundaries for all metrics
- Removed Age column (not useful for modeling)

**Result:** Data now has natural variance.

### Round 3: ppl_REAL_REAL.csv

**Changes applied:**

- Replaced placeholder songs with real piano pieces
- Adjusted performance metrics to reflect song difficulty
- Calibrated Speed (BPM) to match actual song tempos

**Result:** Song difficulty now impacts performance.

### Final Dataset: ppl_REAL_REAL_REAL.csv

- **Size**: 3000 rows × 31 columns
- **Location**: `sas-en-ws-25-26/data/ppl_REAL_REAL_REAL.csv`

**Final characteristics:**

- Realistic noise and variation in all continuous variables
- Meaningful correlations between feedback and improvement
- Consistent user attributes across sessions
- Real song names with appropriate difficulty metrics
  - [[Defining Songs]]
- Proper value distributions reflecting human performance
- No [[Missing Values]]
- No [[Duplicate Values]]
- Realistic outliers retained
- Proper type conversions applied

### Final Fake Dataset: ppl_FAKE.csv

Used Python's `Faker` library to create additional rows.
I did this for two main reasons:

**Final characteristics:**

Same as realistic, except:

- **Size**: 4000 rows x 31 columns
- **Location**: `sas-en-ws-25-26/data/ppl_FAKE.csv`

### Column Preservation

All dataset versions maintain the same 31 columns to ensure compatibility:

1. User ID
2. Session ID
3. Skill Level
4. Session Duration (mins)
5. Practice Time (mins)
6. Song/Exercise ID
7. Learning Path Progress (%)
8. Completion Status
9. Error Rate
10. Time to Correct Mistakes (s)
11. Repetition Rate
12. Accuracy Score (%)
13. Speed (BPM)
14. Rhythm Precision (%)
15. User Engagement (sessions/week)
16. User Feedback
17. Real-Time Feedback Received
18. Adaptive Learning Path Adjustments
19. Performance Improvement
20. challenge_error
21. challenge_accuracy
22. challenge_rhythm
23. challenge_correction
24. challenge_muscle_memory
25. challenge_tempo
26. skill_level_encoded
27. feedback_encoded
28. song_Song A
29. song_Song B
30. song_Song C
31. song_Song D

## Model Storage

Trained models and scalers are stored in the `/models` directory:

```txt
/models
|-- classification_model.joblib
|-- classification_scaler.joblib
|-- regression_model.joblib
|-- regression_scaler.joblib
|-- classification_model_FAKE.joblib
|-- classification_scaler_FAKE.joblib
|-- regression_model_FAKE.joblib
|-- regression_scaler_FAKE.joblib
```

The ones that end with "_FAKE" are trained on `ppl_FAKE.csv`
The others are trained on `ppl_REAL_REAL_REAL.csv`

## File Format

All datasets use the CVS format.
Encoding = UTF-8
