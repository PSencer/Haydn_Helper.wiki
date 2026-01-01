# Missing Values

I checked for missing values using pandas' `isnull()` function.

**No missing values were found in any column.**

```txt
MISSING VALUES PER COLUMN
--------------------------
User ID                               0
Session ID                            0
Age                                   0
Skill Level                           0
Session Duration (mins)               0
Practice Time (mins)                  0
Song/Exercise ID                      0
Learning Path Progress (%)            0
Completion Status                     0
Error Rate                            0
Time to Correct Mistakes (s)          0
Repetition Rate                       0
Accuracy Score (%)                    0
Speed (BPM)                           0
Rhythm Precision (%)                  0
User Engagement (sessions/week)       0
User Feedback                         0
Real-Time Feedback Received           0
Adaptive Learning Path Adjustments    0
Performance Improvement               0
dtype: int64

Total missing: 0
```

This makes sense, as the original data is almost definitely synthetic.
During [[Data Transformation]], I didn't do anything that would erase data,
so all the cells of the dataset are 100% full.
