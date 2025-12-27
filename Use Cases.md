# Use Cases

These are the journeys of the users described in [[Personae]]

## Case 1: Diagnosis

- Primary Actor: Simon
- Scope: Comparison page
- Level: User Goal
- Goal: Compare performance to other people with similar skill level to find
out why he is struggling.

**Success Scenario**:

1. Simon doesn't feel like he is playing as well as he should. He wants to find
out if other people at his skill level are also facing the same issues.
2. He navigates to the "Compare Your Performance" page.
3. He enters his detailed information about his practice sessions.
4. The system compares his metrics to those of other users at his selected
skill level, "Advanced".
5. The system shows Simon several graphs that show him that his input values
are below the advanced average for several performance metrics.
6. The system uses Simon's inputs to calculate several challenges, which
are specific aspects of piano that Simon is struggling with more than average.
7. The system outputs a list of these challenges and a brief description of
them, then recommends that the user should keep these in mind and talk to Sir
Haydn to get personalized guidance on these specific issues.
8. Simon decides to take the offer and receives useful advice to improve
his learning and performance.

## Case 2: Specific Metric Improvement

- Primary Actor: Simon
- Scope: Rhythm Score page
- Level: User Goal
- Goal: Find out what he should change about his practice sessions in order
to practice tempo and rhythm efficiently.

**Success Scenario**:

1. Simon sees that he can hit the right notes, just not at the right time.
2. He wants to come up with specific practice sessions to tackle this specific
issue.
3. He navigates to the "Rhythm Score" page of the app.
4. He enters details about his planned practice method into the fields.
5. The system predicts if this configuration will result in improvement in
Simon's rhythm score.
6. Depending on the result, Simon can try different configurations to see
what sort of practice sessions will result in good progress.

## Case 3: Understanding The Problem

- Primary Actor: Andrea
- Scope: Challenge Impact page
- Level: User Goal
- Goal: Find out more information about a specific issue that she has
recognized in her sessions.

**Success Scenario**:

1. Andrea has recognized that her note accuracy is lower than it should be.
2. She wants to understand if this is normal, and how exactly this would affect
her future progress.
3. She navigates to the "Data Exploration" page and enters her skill level as
"Beginner" and her challenge as "Low Accuracy".
4. The system shows how many sessions of her skill level also struggled with
low accuracy.
5. The system shows the correlation between Low Accuracy and 4 performance
metrics.
6. Andrea understands that almost half of beginners also struggle with this,
and that it negatively affects other performance metrics.
7. She now has a better understanding of her problem, and can start looking
for solutions.

## Case 4: Personalized Guidance

- Primary Actor: Andrea
- Scope: Haydn Helper Chat
- Level: User Goal
- Goal: Get advice on how to best solve a specific challenge.

**Success Scenario**:

1. Andrea knows that her rhythm precision is not good. She tried to look up how
to make it better, but the resources she found are either too overwhelming or
too time-consuming.
2. She navigates to the "Chat with Sir Haydn" page of the app.
3. Andrea starts the chat by stating that she's a beginner and explains that
she struggles with keeping rhythm.
4. The system recognizes her challenge as `challenge_rhythm` and analyzes other
beginner data with this challenge.
5. The system produces a short and concise list of methods/techniques that
can help the user eliminate this challenge.
6. Andrea can easily understand what Sir Haydn has suggested, and decides
to try out the methods it mentioned.

## Case 5: Session Efficiency

- Primary Actor: Andrea
- Scope: Will I Improve? page
- Level: User Goal
- Goal: Find out what she needs to change in her practice sessions to improve
more.

**Success Scenario**:

1. Andrea wants to understand what area she should focus on to learn more
efficiently.
2. She navigates to the "Will I Improve?" page of the app.
3. She enters details about her past practice sessions into the fields.
4. The system predicts if this configuration of session and performance details
will result in noticeable improvement.
5. Andrea sees that her accuracy is having a major impact on her improvement
and decides to focus on that specific aspect.

## UML Diagram

![UML Diagram](pictures/Use_Cases.png)
