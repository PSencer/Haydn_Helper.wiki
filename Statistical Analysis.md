# Statistical Analysis

## Overview

The final dataset contains 3,000 practice sessions from 200 unique users,
with each user having 15 recorded practice sessions.

## 5-Number-Evaluation

### Session Metrics

- **Session Duration (mins)**
  - Min: 18.00
  - Q1: 29.36
  - Median: 39.46
  - Q3: 49.07
  - Max: 62.00
  - Mean: 39.52
  - Std Dev: 11.74

- **Practice Time (mins)**
  - Min: 13.00
  - Q1: 18.68
  - Median: 24.30
  - Q3: 32.91
  - Max: 60.00
  - Mean: 26.80
  - Std Dev: 9.96

### Performance Metrics

- **Error Rate**
  - Min: 0.00
  - Q1: 1.72
  - Median: 3.84
  - Q3: 6.71
  - Max: 10.00
  - Mean: 4.31
  - Std Dev: 3.10

- **Accuracy Score (%)**
  - Min: 68.00
  - Q1: 77.31
  - Median: 84.70
  - Q3: 92.33
  - Max: 100.00
  - Mean: 84.77
  - Std Dev: 9.15

- **Rhythm Precision (%)**
  - Min: 78.00
  - Q1: 84.07
  - Median: 89.33
  - Q3: 95.29
  - Max: 100.00
  - Mean: 89.52
  - Std Dev: 6.70

- **Speed (BPM)**
  - Min: 90.00
  - Q1: 90.00
  - Median: 149.00
  - Q3: 150.00
  - Max: 153.00
  - Mean: 132.21
  - Std Dev: 25.61

- **Time to Correct Mistakes (s)**
  - Min: 4.00
  - Q1: 7.33
  - Median: 10.74
  - Q3: 15.33
  - Max: 21.00
  - Mean: 11.48
  - Std Dev: 5.02

## Distributions

### Skill Level

- **Beginner**: 1,515 sessions (50.5%)
- **Intermediate**: 1,035 sessions (34.5%)
- **Advanced**: 450 sessions (15.0%)

This reflects reality, most people never get past the "beginner" level
of learning an instrument.

### User Feedback

User feedback on practice sessions is fairly balanced:

- "Needs improvement": ~737 sessions (24.6%)
- "Challenging!": ~777 sessions (25.9%)
- "Good progress": ~758 sessions (25.3%)
- "Great session!": ~728 sessions (24.3%)

![Feedback graph](pictures/feedback.png)

### Performance Improvement

#### Realistic Dataset

- **No Improvement**: 2,178 sessions (72.6%)
- **Improvement**: 822 sessions (27.4%)

In my opinion, this imbalanced distribution is realistic, as consistent
improvement is challenging and not achieved in every practice session.

#### Fake Dataset

- **No Improvement**: 2178 sessions (55.9%)
- **Improvement**: 1722 sessions (46.1%)

This more balanced dataset is healthier for models.

### Songs

Practice sessions are distributed across four songs of varying difficulty:

- **Song A (Twinkle Twinkle Little Star)**: ~750 sessions (25%)
- **Song B (Ode to Joy)**: ~750 sessions (25%)
- **Song C (Für Elise)**: ~750 sessions (25%)
- **Song D (Minuet in G)**: ~750 sessions (25%)

![Songs graph](pictures/song_comparison.png)

## Key Observations

1. **Realistic Variability**: After noise injection, continuous variables now show
natural variation with standard deviations appropriate for human performance data.
2. **No Missing Data**: The dataset is complete with no missing values in any column.
3. **No Duplicates**: Each row represents a unique practice session
with no duplicate entries.
4. **Correlation with Feedback**: Performance improvement now correlates
meaningfully with user feedback, with "Good progress" sessions showing the
highest improvement rate (38.9%).
5. **Song Difficulty Impact**: Different songs show distinct performance
characteristics matching their difficulty levels, with easier songs (Song A)
showing lower error rates and higher accuracy.
