# Outliers

## Initial Problem

The original synthetic dataset had unnatural value ranges with very strict
minimum and maximum bounds. These artificial limits created unrealistic
distributions that didn't reflect real-world piano practice data, where
performance naturally varies and sometimes produces outlier values.

I decided to inject randomness to all the values to create at least
natural seeming values and outliers.

## Noise Injection and Clipping

For seven continuous numerical columns, a noise factor was applied followed by
clipping to realistic min/max bounds:

| Column | Noise Level | Min | Max | Rationale |
|--------|-------------|-----------|-----------|-----------|
| Session Duration (mins) | 3% | 18 | 62 | Sessions shorter than 18 min are too brief for meaningful practice; longer than 62 min leads to fatigue |
| Practice Time (mins) | 4% | 13 | 60 | Active practice time with breaks accounted for |
| Error Rate | 20% | 0 | 10 | High variation in mistakes; 10+ errors per measure indicates inability to play |
| Accuracy Score (%) | 2% | 68 | 100 | Below 68% suggests random playing; 100% is perfect performance |
| Rhythm Precision (%) | 2.5% | 78 | 100 | Timing accuracy rarely drops below 78% for anyone attempting to follow rhythm |
| Learning Path Progress (%) | 2% | 38 | 100 | Progress metric; 38% allows for mid-course students |
| Time to Correct Mistakes (s) | 15% | 4 | 21 | Quick corrections (4s) to slow self-correction (21s) |

### Method

```python
# Example
noise = np.random.normal(1.0, noise_level, size=len(df))
df[column] = df[column] * noise
df[column] = np.clip(df[column], min_value, max_value)
```

1. Multiplies existing values by a noise factor drawn from a normal distribution
2. Clips results to stay within realistic boundaries
3. Preserves the general trend while adding natural variation
