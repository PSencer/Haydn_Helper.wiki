# Feature Engineering

## List of Features & Targets

**Features (X):**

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

> For the regression model, Rhythm Precision (%) is removed.

**Target (y):**

- **Classification:** Performance Improvement
- **Regression:** Rhythm Precision (%)

## Challenges

Features 18 - 23 are not in the original data.
Here is how/why I made them:

The whole point of this system is to help people learn
how to play the piano. So the system needs to understand
what they're actually struggling with.

Each challenge correlates to some performance metric in the
data being lower/higher than the mean.

| Challenge | Performance Metric | Threshold |
|-----------|--------------------|-----------|
| challenge_error | Error Rate | 4.3% |
| challenge_accuracy | Accuracy Score (%) | 84.77% |
| challenge_rhythm | Rhythm Precision (%) | 89.52% |
| challenge_correction | Time to Correct Mistakes (s) | 11.47 s |
| challenge_tempo | Speed (BPM) & Error Rate | song dependent |
| challenge_muscle_memory | Rhythm Precision (%) & Time to Correct Mistakes (s) | - |

## Encoding Categorical -> Numerical

### Skill Level

Instead of strings, I mapped them to integers.

- "Beginner"     -> 0
- "Intermediate" -> 1
- "Advanced"     -> 2

### User Feedback

Same as above.

- "Needs improvement"-> 0,
- "Challenging!"-> 1,
- "Good progress"-> 2,
- "Great session!"-> 3

### Song/Exercise ID

I can't just assign integers to each song, as the system
may think something like "Song D (3) > Song B (1)". Which doesn't
make sense.

So instead I used *one-hot encoding*, where each song
becomes a new column in the dataset.

These are the new columns created:

`['skill_level_encoded', 'feedback_encoded', 'song_Song A', 'song_Song B', 'song_Song C', 'song_Song D']`

## Split & Scale

The features have very different ranges, so
things like "Sped (BPM)" would dominate the model.

I used the `StandardScaler()` from sklearn.

For both classification and regression the split is:
80% Training, 20% Testing.
