# Data Transformation

I had to make a lot of changes to the original dataset to make it resemble
something realistic. Each big change is described in order as "rounds".

## Round 1: Feedback-Improvement Correlation

**Problem**: In the original dataset, user feedback had zero correlation with
performance improvement. Sessions rated "Great session!" improved at the same
rate as "Needs improvement."

**Solution**: Manually assigned improvement probabilities based on feedback quality:

| User Feedback | Improvement Probability |
|---------------|------------------------|
| Good progress | 42% (highest) |
| Great session! | 32% |
| Challenging! | 25% |
| Needs improvement | 13% (lowest) |

**Method**: For each row, randomly reassigned the Performance Improvement value based on the feedback's probability distribution.

**Result**:

- "Good progress" sessions now show 38.9% improvement rate
- "Needs improvement" sessions show only 14.4% improvement rate
- Feedback became a meaningful predictor

**Additional Changes**:

- Fixed user skill levels to remain consistent across all 15 sessions per user
- Dropped the Age column (not useful for modeling)

## Round 2: Injecting Realistic Noise

**Problem**: Continuous variables had only integer values with perfectly flat
distributions. Real human performance data has natural variance.

**Solution**: Added controlled randomness while setting realistic boundaries.

For 7 continuous variables, applied multiplicative noise then clipped to realistic bounds:

| Variable | Noise Level | Min | Max | Reason |
|----------|-------------|-----|-----|-----------|
| Session Duration (mins) | 3% | 18 | 62 | Under 18 min too short; over 62 min leads to fatigue |
| Practice Time (mins) | 4% | 13 | 60 | Active practice excluding breaks |
| Error Rate | 20% | 0 | 10 | High variance in mistakes; 10+ indicates inability to play |
| Accuracy Score (%) | 2% | 68 | 100 | Below 68% is random playing; 100% is perfect |
| Rhythm Precision (%) | 2.5% | 78 | 100 | Timing accuracy rarely below 78% if trying |
| Learning Path Progress (%) | 2% | 38 | 100 | Mid-course students start at ~38% |
| Time to Correct Mistakes (s) | 15% | 4 | 21 | Quick (4s) to slow self-correction (21s) |

**Method**:

```python
1. Generate noise: value * random_normal(1.0, noise_level)
2. Clip to bounds: min(max(value, minimum), maximum)
```

**Result**: Data now shows natural human performance variance with some
extreme values (outliers) that represent sessions that were way better/worse
than average.

## Round 3: Real Songs with Difficulty

**Problem**: The placeholder "Song A/B/C/D" had identical performance metrics.
In a piano learning dataset, song choice should matter.

**Solution**: Replaced placeholders with real piano pieces and adjusted metrics
to match difficulty.

See [[Defining Songs]] for full details.

**Song Assignments**:

- Song A → Twinkle Twinkle Little Star (Easy)
- Song B → Ode to Joy (Easy-Medium)
- Song C → Für Elise (Medium-Hard)
- Song D → Minuet in G (Medium)

**Result**: Song difficulty now meaningfully impacts performance.

## Round 4: Feature Engineering

### Challenge Indicators

Created 6 binary features to identify specific learning obstacles:
This should help the system give more precise advice, rather than just saying
"practice more".

**Thresholds**: Computed mean values for each performance metric
across the entire dataset, then created binary flags.

| Challenge | Condition | Threshold |
|-----------|-----------|-----------|
| challenge_error | Error Rate > mean | 4.31% |
| challenge_accuracy | Accuracy Score < mean | 84.77% |
| challenge_rhythm | Rhythm Precision < mean | 89.52% |
| challenge_correction | Time to Correct > mean | 11.48s |
| challenge_tempo | (Song BPM > song average) AND (Error Rate > mean) | Song-specific |
| challenge_muscle_memory | (Rhythm < mean) AND (Correction time > mean) | Combined |

**Result**: 44-51% of sessions have each challenge type.

### Categorical Encoding

**Label Encoding** (for ordered categories):

| Category | Encoded Values |
|----------|----------------|
| Skill Level | Beginner=0, Intermediate=1, Advanced=2 |
| User Feedback | Needs improvement=0, Challenging!=1, Good progress=2, Great session!=3 |

**One-Hot Encoding** (for unordered categories):

Song/Exercise ID → 4 binary columns:

- `song_Song A`, `song_Song B`, `song_Song C`, `song_Song D`

**Result**:

- Label encoding for ordinal relationships
  - (beginner < advanced)
- One-hot encoding for nominal categories where no ordering exists
  - (Song A isn't "less than" Song C)

### Feature Scaling

Applied `StandardScaler` to all numerical features:

```python
scaled_value = (value - mean) / standard_deviation
```

**Separate Scalers**:

- `classification_scaler.joblib` - All 23 features
- `regression_scaler.joblib` - Excludes Rhythm Precision (it's the target)

**Data Split**:

- 80% training (2,400 sessions)
- 20% testing (600 sessions)
- Random state: 55 (reproducibility)

**Final Feature Count**: Started with 20 columns → Ended with 31 columns

## Round 5: Fake Data Generation

**Problem**: Severe class imbalance - 72.6% "no improvement" vs 27.4% "improvement". Models could learn to always predict "no improvement" and still be 72% accurate.

**Solution**: Generate synthetic sessions using Python's `Faker` library.

### New Data

**800 Improvement Sessions**:

- Better performance: lower error rates, higher accuracy
- More positive user feedback
- All set to Performance Improvement = 1

**200 Edge Cases**:

- 100 exceptional sessions: 0-2% error, 92-100% accuracy, 4-8s correction
- 100 struggling sessions: 7-10% error, 68-75% accuracy, 16-21s correction

**Generation Method**:

1. Define probability distributions for each feature based on realistic data
2. Sample from distributions using `np.random` and `random.choice`
3. Calculate challenge indicators based on thresholds
4. Apply all encodings (skill level, feedback, songs)
5. Assign synthetic User IDs 201-300

**Result**:

- Original: 3,000 rows, 27.4% improvement
- Augmented: 4,000 rows, 43.1% improvement
- Better balance: 56.9% no improvement, 43.1% improvement

## Round 6: Fake Data Adjustments

Upon testing, I realised that the regression model is actually useless.
Even with the worst combination of inputs, it always predicted that the rhythm
precision would be 94%. I figured that this was because the range was so small
(78-100), so I decided to change this column in the fake dataset.

Now, the range is between 50% to 100%. And the model is much much more accurate
on this dataset than the other.

## Final Feature Set

### Classification Model

**23 Features**:

1. Error Rate
2. Accuracy Score (%)
3. Rhythm Precision (%)
4. Speed (BPM)
5. Time to Correct Mistakes (s)
6. Repetition Rate
7. User Engagement (sessions/week)
8. Practice Time (mins)
9. Session Duration (mins)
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

**Target**: Performance Improvement (0 or 1)

### Regression Model

**22 Features**: Same as classification, excluding Rhythm Precision (target variable)

**Target**: Rhythm Precision (%) (continuous: 78-100 Real, 52-100 Fake)
