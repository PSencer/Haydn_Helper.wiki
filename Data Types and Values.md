# Data Types and Values

The dataset contains **31 columns** with a mix of numerical, categorical, and boolean data types.

## Column Details

### Identifier Columns

| Column Name | Data Type | Description | Values |
|-------------|-----------|-------------|-------------|
| Unnamed: 0 | int64 | Row index | 0 - 2999 |
| User ID | int64 | Unique user identifier | 1 - 200 |
| Session ID | int64 | Practice session number | 1 - 15 |

### Categorical Columns

| Column Name | Data Type | Description | Values |
|-------------|-----------|-------------|-----------------|
| Skill Level | object (string) | User's skill level | "Beginner", "Intermediate", "Advanced" |
| User Feedback | object (string) | Session self-assessment | "Needs improvement", "Challenging!", "Good progress", "Great session!" |

### Continuous Numerical Columns

| Column Name | Data Type | Description | Values |
|-------------|-----------|-------------|-------------|
| Session Duration (mins) | float64 | Total session length | 18.00 - 62.00 |
| Practice Time (mins) | float64 | Active practice time | 13.00 - 60.00 |
| Learning Path Progress (%) | float64 | Course completion percentage | 38.00 - 100.00 |
| Error Rate | float64 | Mistakes per measure | 0.00 - 10.00 |
| Time to Correct Mistakes (s) | float64 | Average correction time | 4.00 - 21.00 |
| Accuracy Score (%) | float64 | Note accuracy percentage | 68.00 - 100.00 |
| Rhythm Precision (%) | float64 | Timing accuracy percentage | 78.00 - 100.00 |

### Discrete Numerical Columns

| Column Name | Data Type | Description | Values |
|-------------|-----------|-------------|-------------|
| Completion Status | int64 | Session completed (1) or not (0) | 0, 1 |
| Repetition Rate | int64 | Number of section repeats | 0 - 10 |
| Speed (BPM) | int64 | Beats per minute | 90, 143, 144, 150, 153 |
| User Engagement (sessions/week) | int64 | Practice frequency | 1 - 7 |
| Real-Time Feedback Received | int64 | Feedback instances during session | 0 - 20 |
| Adaptive Learning Path Adjustments | int64 | Path modifications made | 0 - 10 |
| Performance Improvement | int64 | Improvement achieved (1) or not (0) | 0, 1 |

### Challenge Indicator Columns (Binary)

| Column Name | Data Type | Description | Values |
|-------------|-----------|-------------|--------|
| challenge_error | int64 | High error rate present | 0, 1 |
| challenge_accuracy | int64 | Low accuracy present | 0, 1 |
| challenge_rhythm | int64 | Rhythm issues present | 0, 1 |
| challenge_correction | int64 | Slow correction time | 0, 1 |
| challenge_muscle_memory | int64 | Muscle memory issues | 0, 1 |
| challenge_tempo | int64 | Tempo maintenance issues | 0, 1 |

### Encoded Columns

| Column Name | Data Type | Description | Values |
|-------------|-----------|-------------|--------|
| skill_level_encoded | int64 | Numerical encoding of skill level | 0 (Beginner), 1 (Intermediate), 2 (Advanced) |
| feedback_encoded | int64 | Numerical encoding of feedback | 0-3 (ordered by positivity) |

### One-Hot Encoded Song Columns

| Column Name | Data Type | Description | Values |
|-------------|-----------|-------------|--------|
| song_Song A | bool | Twinkle Twinkle Little Star | True, False |
| song_Song B | bool | Ode to Joy | True, False |
| song_Song C | bool | Für Elise | True, False |
| song_Song D | bool | Minuet in G | True, False |

## Target Variables

### Classification Target

**Performance Improvement:** Whether the user
showed measurable improvement after the practice session.

### Regression Target

**Rhythm Precision (%):** Representing the accuracy of timing in the performance.
