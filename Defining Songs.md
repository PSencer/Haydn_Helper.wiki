# Defining Songs

This was a big and important part of the [[Data Transformation]] stage.

## The Issue

The problem with the original was that the songs didn't have any impact on the
data at all. In fact, they were basically all the same:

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

This made the choice of song useless in a *piano learning* dataset, which
is unacceptable.

## The Solution

I decided to have each song A, B, C, and D correspond to a real song for the
piano, with different difficulty for each song.

I chose 4 very popular songs that had a lot of existing information about them:

- Song A -> Twinkle Twinkle Little Star
- Song B -> Ode to Joy
- Song C -> Für Elise (beginning)
- Song D -> Minuet in G

I created profiles for each of them that represent generally how difficult
each song should be:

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

After that, I adjusted the metrics accordingly by masking the profiles and
clipping the max/min values to values I thought were appropriate.

**Result:**

```txt
New Song Properties:
--------------------------------------------------
                  Error Rate  Accuracy Score (%)  Rhythm Precision (%)  \
Song/Exercise ID                                                         
Song A                  3.00               87.64                 91.61   
Song B                  4.00               84.98                 89.91   
Song C                  5.22               82.04                 87.15   
Song D                  4.74               84.00                 89.02   

                  Speed (BPM)  Time to Correct Mistakes (s)  \
Song/Exercise ID                                              
Song A                  92.15                         10.03   
Song B                 141.62                         11.01   
Song C                 141.86                         12.80   
Song D                 147.18                         11.98   

                  Performance Improvement  
Song/Exercise ID                           
Song A                               0.30  
Song B                               0.25  
Song C                               0.28  
Song D                               0.27  
```
