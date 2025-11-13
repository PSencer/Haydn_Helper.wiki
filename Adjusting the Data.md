# Adjusting The Dataset

## Problem Description

The data is most likely synthetic.
The distributions are too perfect, they don't really reflect reality.

For example, this graph:

![Performance Improvement by Feedback](improve_feedback.png)

This shows that the feedback users gave on sessions had practically
no impact on whether they actually improved or not.

This means I have two options:

1. Adjust the system in a way that can work with these
limitations.
2. Adjust the data to be more random/noisy to reflect
reality better.

I've decided to go with option 2. In this page, I will document
the adjustments I made and the reasons for them.

> All random values used `np.random.seed(55)`

## Changes Made

### 1. Feedback-Improvement Ratio

The "Performance Improvement" is a boolean. So I manually set the chances
of it being 1 or 0 based on the feedback. Here's my distribution:

- "Good progress": 42% (Highest)
- "Great session!": 32%
- "Challenging!": 25%
- "Needs improvement": 13% (Lowest)

With this, here's the new Feedback-Improvement graph:

![Better Performance Improvement by Feedback](improve_feedback_2.png)

```txtNew improvement rates by feedback category:
                   sum  count      mean
User Feedback                          
Challenging!       191    777  0.245817
Good progress      295    758  0.389182
Great session!     230    728  0.315934
Needs improvement  106    737  0.143826

Overall improvement rate: 27.40%
```

So the number of each type of feedback is the same, but their impact on
improvement is much more realistic.

### 2. Fixing User Skill Levels

The original dataset had 15 rows per unique User ID. This is fine on paper,
however each of the rows had a random age and skill level. For example,
User ID 1 was simultaneously a 42 year old intermediate player *and*
a 28 year old beginner.

To fix this, I assigned a random skill level to each user ID.
Just like last time, they were weighted based on what I thought
was realistic.

- Beginner: 50%
- Intermediate: 32%
- Advanced: 18%

```txt
SKILL LEVEL DISTRIBUTION
-------------------------
Skill Level
Beginner        1515
Intermediate    1035
Advanced         450
Name: count, dtype: int64

Total users: 3000
```

Also, I just dropped the Age column entirely, since it wasn't
useful for training anyway.

### 3. Injecting Randomness to Continuous Values

Certain columns with continuous values only had whole numbers.
Their distributions were very flat and unhelpful. And they had
very strict max and min values, which is very unrealistic for this
type of data.

The columns in question:

- Session Duration
- Practice Time
- Accuracy Score
- Rhythm Precision
- Learning Path Progress
- Time to Correct Mistakes
- Error Rate

I set a *noise level* for each of these, along with a max and min value.
Multiplied each value in those rows with the noise, and added it to each.
And then *clipped* the values to the max and min (meaning they can go slightly
above or below them). This made the whole dataset much more realistic.

Here are the noise levels I used:

| Column | Noise Level | Min | Max |
|--------|-------------|---------|---------|
| Session Duration (mins) | 3% | 18 | 62 |
| Practice Time (mins) | 4% | 13 | 60 |
| Accuracy Score (%) | 2% | 68 | 100 |
| Rhythm Precision (%) | 2.5% | 78 | 100 |
| Learning Path Progress (%) | 2% | 38 | 100 |
| Time to Correct Mistakes (s) | 15% | 4 | 21 |
| Error Rate | 20% | 0 | 10 |

### 4. Defining Real Songs

Right now, the "Song/Exercise ID" column is worse than useless.
The data inside are just placeholders, Song A-D, and when I checked
the actual impact that each song had, I found this:

```txt
Song Properties
-------------------------
                  Error Rate  Accuracy Score (%)  Rhythm Precision (%)  \
Song/Exercise ID                                                         
Song A                  4.47               84.56                 89.29   
Song B                  4.64               84.76                 89.26   
Song C                  4.52               84.15                 89.05   
Song D                  4.53               84.51                 89.65   

                  Speed (BPM)  Time to Correct Mistakes (s)  \
Song/Exercise ID                                              
Song A                 124.36                         11.99   
Song B                 124.75                         11.75   
Song C                 124.70                         11.77   
Song D                 124.37                         11.90   

                  Performance Improvement
Song/Exercise ID                                                        
Song A                               0.30
Song B                               0.25
Song C                               0.28
Song D                               0.27
```

Not only were the songs not even real, they had **NO EFFECT** on
the performance metrics at all.

I decided to pick 4 well-known songs with defined difficulty levels
and sub them in for the placeholders. Then, I adjusted the performance
metrics based on the chosen difficulty.

**Chosen Songs:**

- Song A -> Twinkle Twinkle Little Star (easy)
- Song B -> Ode to Joy (easy-medium)
- Song C -> Für Elise (medium-hard)
- Song D -> Minuet in G (medium)

Here is how I defined each metric for each song:

```txt
Song A: Twinkle Twinkle Little Star (Easy)
 - Target Error Rate: 3.0%
 - Target Accuracy: 88.0%
 - Target Speed: 90 BPM

Song B: Ode to Joy (Easy-Medium)
 - Target Error Rate: 4.0%
 - Target Accuracy: 85.0%
 - Target Speed: 144 BPM

Song C: Für Elise (beginning) (Medium-Hard)
 - Target Error Rate: 5.5%
 - Target Accuracy: 82.0%
 - Target Speed: 144 BPM

Song D: Minuet in G (Medium)
 - Target Error Rate: 4.8%
 - Target Accuracy: 84.0%
 - Target Speed: 153 BPM
```

There wasn't a specific dataset I checked
to come up with these metrics. They were just rough
estimations to set each song apart in difficulty.

After the adjustments, the new song properties look
like this:

```txt
New Song Properties:
--------------------------------------------------
                  Error Rate  Accuracy Score (%)  Rhythm Precision (%)  \
Song/Exercise ID                                                         
Song A                  3.00                88.0                  92.0   
Song B                  4.00                85.0                  90.0   
Song C                  5.49                82.0                  87.0   
Song D                  4.80                84.0                  89.0   

                  Speed (BPM)  Time to Correct Mistakes (s)  \
Song/Exercise ID                                              
Song A                  90.00                          10.0   
Song B                 142.96                          11.0   
Song C                 143.12                          13.0   
Song D                 152.86                          12.0   

                  Performance Improvement  
Song/Exercise ID                           
Song A                               0.30  
Song B                               0.25  
Song C                               0.28  
Song D                               0.27  
```

- I decided to keep Performance Improvement random, as it's my target variable.
