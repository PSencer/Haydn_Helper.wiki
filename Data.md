# Data

**Source:** [Kaggle | Personalized Piano Learning Dataset](https://www.kaggle.com/datasets/ziya07/personalized-piano-learning-dataset)
> IMPORTANT NOTE!
>
> This dataset is most likely synthetic, and I made some heavy changes
> to it to make it more realistic and better for Machine Learning
> algorithms. Details of the changes can be found on [[Adjusting the Data]]
> page.

## Description

> This dataset is designed to simulate and analyze learner interactions
> on an online piano learning platform.

\- ZIYA (original dataset uploader)

The columns of the `personalized_piano_learning_dataset.csv` are:

1. User ID: Unique identifier for each user.
2. Session ID: ID of the practice session.
3. Age: Age of the user.
4. Skill Level: Users chosen skill level (Beginner/Intermediate/Advanced).
5. Session Duration (minutes): How long the practice session lasted.
6. Practice time (minutes): Time spent practicing between sessions.
7. Song/Exercise ID: ID of the exercise used for the session.
8. Learning Path Progress (%): Percentage of sessions that the user's completed.
9. Completion Status: Has the user completed the session?
10. Error Rate: Errors made during the session.
11. Time to Correct Mistakes (seconds): Time taken to correct a previous mistake.
12. Repetition Rate: How much a part of the exercise was repeated.
13. Accuracy Score (%): How accurately the song/exercise was played.
14. Speed (BPM): How many beats per minute the song has.
15. Rhythm Precision (%): The rate of notes played with the same rhythm as the song.
16. User Engagement (Sessions/Week): How many sessions per week that a user did.
17. User Feedback: Text-based rating received from a user.
18. Real-Time Feedback Received: Whether or not feedback was received in the session.
19. Adaptive Learning Path Adjustments: Whether or not the user adjusted their
  learning approach.
20. Performance Improvement: Whether or not the performance of a song/exercise
  was better.

### Dataset Overview

**Original DataFrame head:**

|    |   User ID |   Session ID |   Age | Skill Level   |   Session Duration (mins) |   Practice Time (mins) | Song/Exercise ID   |   Learning Path Progress (%) |   Completion Status |   Error Rate |   Time to Correct Mistakes (s) |   Repetition Rate |   Accuracy Score (%) |   Speed (BPM) |   Rhythm Precision (%) |   User Engagement (sessions/week) | User Feedback     |   Real-Time Feedback Received |   Adaptive Learning Path Adjustments |   Performance Improvement |
|---:|----------:|-------------:|------:|:--------------|--------------------------:|-----------------------:|:-------------------|-----------------------------:|--------------------:|-------------:|-------------------------------:|------------------:|---------------------:|--------------:|-----------------------:|----------------------------------:|:------------------|------------------------------:|-------------------------------------:|--------------------------:|
|  0 |         1 |            1 |    42 | Intermediate  |                        58 |                     48 | Song C             |                           66 |                   1 |            5 |                              8 |                 1 |                   90 |           130 |                     85 |                                 6 | Great session!    |                             1 |                                    1 |                         0 |
|  1 |         1 |            2 |    28 | Beginner      |                        23 |                     16 | Song A             |                           61 |                   1 |            7 |                             11 |                 1 |                   74 |           139 |                     96 |                                 5 | Good progress     |                             1 |                                    1 |                         0 |
|  2 |         1 |            3 |    35 | Beginner      |                        27 |                     15 | Song D             |                           51 |                   0 |            5 |                              5 |                 2 |                   72 |           147 |                     89 |                                 2 | Needs improvement |                             0 |                                    1 |                         0 |
|  3 |         1 |            4 |    23 | Intermediate  |                        36 |                     25 | Song B             |                           72 |                   0 |            9 |                              6 |                 3 |                   84 |           109 |                     93 |                                 6 | Great session!    |                             0 |                                    0 |                         0 |
|  4 |         1 |            5 |    18 | Beginner      |                        49 |                     20 | Song C             |                           92 |                   0 |            7 |                              9 |                 2 |                   79 |           119 |                     87 |                                 4 | Great session!    |                             0 |                                    1 |                         0 |

**DataFrame Info:**

|       |   User ID |   Session ID |       Age |   Session Duration (mins) |   Practice Time (mins) |   Learning Path Progress (%) |   Completion Status |   Error Rate |   Time to Correct Mistakes (s) |   Repetition Rate |   Accuracy Score (%) |   Speed (BPM) |   Rhythm Precision (%) |   User Engagement (sessions/week) |   Real-Time Feedback Received |   Adaptive Learning Path Adjustments |   Performance Improvement |
|:------|----------:|-------------:|----------:|--------------------------:|-----------------------:|-----------------------------:|--------------------:|-------------:|-------------------------------:|------------------:|---------------------:|--------------:|-----------------------:|----------------------------------:|------------------------------:|-------------------------------------:|--------------------------:|
| count | 3000      |   3000       | 3000      |                 3000      |             3000       |                    3000      |         3000        |   3000       |                     3000       |        3000       |            3000      |     3000      |             3000       |                        3000       |                   3000        |                          3000        |               3000        |
| mean  |  100.5    |      8       |   41.216  |                   39.4977 |               26.713   |                      69.8213 |            0.499    |      4.57433 |                       11.921   |           2.528   |              84.5093 |      124.547  |               89.2827  |                           4.01767 |                      0.488    |                             0.496    |                  0.225    |
| std   |   57.7439 |      4.32121 |   13.5411 |                   11.5178 |                9.65956 |                      17.231  |            0.500082 |      2.86063 |                        4.34186 |           1.11578 |               8.66   |       14.6465 |                5.82094 |                           1.42643 |                      0.499939 |                             0.500067 |                  0.417652 |
| min   |    1      |      1       |   18      |                   20      |               15       |                      40      |            0        |      0       |                        5       |           1       |              70      |      100      |               80       |                           2       |                      0        |                             0        |                  0        |
| 25%   |   50.75   |      4       |   30      |                   29      |               19       |                      55      |            0        |      2       |                        8       |           2       |              77      |      112      |               84       |                           3       |                      0        |                             0        |                  0        |
| 50%   |  100.5    |      8       |   41      |                   39      |               24       |                      70      |            0        |      5       |                       12       |           3       |              85      |      125      |               89       |                           4       |                      0        |                             0        |                  0        |
| 75%   |  150.25   |     12       |   53      |                   49      |               33       |                      85      |            1        |      7       |                       16       |           4       |              92      |      137      |               94       |                           5       |                      1        |                             1        |                  0        |
| max   |  200      |     15       |   64      |                   59      |               58       |                      99      |            1        |      9       |                       19       |           4       |              99      |      149      |               99       |                           6       |                      1        |                             1        |                  1        |

Since the data is synthetic, there are no missing values for any features.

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

## Key Features for the System

**Task of the system:** To give users specific strategies based on
the challenges they are facing while learning piano.

For this, the most important features for our system are:

- Skill Level
- Error Rate
- Accuracy Score
- Speed
- Rhythm Precision
- User Feedback
- Time to Correct Mistakes
- Performance Improvement

### Skill Level

- **Type:** Categorical.
  - Beginner, Intermediate, Advanced
- **Distribution:** Roughly balanced.

```txt
SKILL LEVEL DISTRIBUTION
-------------------------
Skill Level
Intermediate    1015
Beginner         994
Advanced         991
Name: count, dtype: int64

Total users: 3000
```

- **Importance:** We need to recommend users strategies that are tailored to
their needs. The exercises/practice strategies shouldn't be too hard
or too easy.

### Error Rate

- **Type:** Numerical
  - 0 - 9

- **Distribution:**

```txt
ERROR RATE DISTRIBUTION
-------------------------
Error Rate
3    329
9    317
6    316
5    311
7    305
0    292
8    291
4    288
1    285
2    266
Name: count, dtype: int64

Mean: 4.574333333333334
```

- **Importance:** High error rates usually mean that a user is struggling
technically (i.e. their muscle memory needs more training.) and/or their
current material is too hard for their level. The system can help identify
this problem and provide solutions.

### Accuracy Score

- **Type:** Percentage
  - %

- **Distribution:** (Top 10)

```txt
ACCURACY DISTRIBUTION
----------------------
Accuracy Score (%)
92    120
70    118
81    113
77    112
91    112
83    111
75    111
85    109
90    107
94    107
Name: count, dtype: int64

Mean: 84.50933333333333
```

- **Importance:** Low accuracy means that users are having trouble
hitting the correct notes while playing. This helps the system
identify users who probably need slower tempos, easier exercises
or more muscle memory practice.

### Speed

- **Type:** Numerical
  - 100 - 149

- **Distribution:** (Top 10)

```txt
SPEED DISTRIBUTION
------------------
Speed (BPM)
147    75
101    75
149    71
127    70
134    69
124    69
110    68
119    65
118    65
114    64
Name: count, dtype: int64

Mean: 124.547
```

- **Importance:** The speed indicates the [[Beats Per Minute]], if
users are struggling with high speed songs, then the system will use
this feature to recommend them slower ones.

### Rhythm Precision

- **Type:** Percentage
  - %

- **Distribution:** (Top 5)

```txt
RHYTHM DISTRIBUTION
-------------------
Rhythm Precision (%)
82    170
81    169
84    163
85    162
96    161
Name: count, dtype: int64

Mean: 89.28266666666667
```

- **Importance:** This indicates how often the users are able to
hit the notes on the beat (doesn't have to be the correct note.)
The system can use this to identify users with technical problems
who need more finger/muscle memory training.

### User Feedback

- **Type:** Categorical
  - Great session!
  - Good progress
  - Needs improvement
  - Challenging!

- **Distribution:**

```txt
USER FEEDBACK DISTRIBUTION
--------------------------
User Feedback
Challenging!         777
Good progress        758
Needs improvement    737
Great session!       728
Name: count, dtype: int64
```

- It's almost perfectly balanced. (Most likely a symptom of this
  dataset not being real.)

- **Importance:** The system can use this to see what sort of exercises
that users were satisfied with (or not satisfied with). Using it
to recommend strategies that will not only improve the users
ability, but also ones that the user will like.

### Time to Correct Mistakes

- **Type:** Numerical
  - 5 - 19

- **Distribution:** (Top 10)

```txt
CORRECTION TIME DISTRIBUTION
-----------------------------
Time to Correct Mistakes (s)
7     233
16    215
12    212
6     208
5     208
15    208
13    205
19    203
14    201
9     199
Name: count, dtype: int64

Mean: 11.921
```

- **Importance:** If users are taking a long time to correct their mistakes, then
the exercises they are doing are probably too difficult for their
skill level. The system can recognize this, and help them pick
something more appropriate.

### Performance Improvement

- **Type:** Boolean
  - 0 or 1

- **Distribution:**

```txt
PERFORMANCE IMPROVEMENT
-----------------------
Performance Improvement
0    2325
1     675
Name: count, dtype: int64
```

- **Importance:** This is the key feature for our system. It allows
our AI to find strategies that had a real impact on users before.

## Insights

- **Low Improvement Rate:** Only ~22% of sessions show performance improvement.
So our system has the opportunity to make a real impact and help these people.
- **High Error Rates:** A lot of the struggles that users are facing seem to
be technical in nature (i.e. They can't hit the right notes). Our system
should focus on strategies that target this area.
  - However, users rhythm accuracy is is actually quite high (~90%), which
  means the issue largely lies on note selection.
