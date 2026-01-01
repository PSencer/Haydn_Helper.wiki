# Limitations

## The Data

The original dataset is very synthetic and was not suitable for machine
models. I asked the professor if I could make changes to the data to make it
better, or if I should just find a new dataset. He encouraged me to do the
former, you can view all the changes I made in the [[Data Transformation]]
page.

Unfortunately, even with all the changes, the data doesn't really include
specific techniques and methods of training. This entire project revolves
around the Joseph Haydn chatbot, which is supposed to give users specific
techniques and advice to overcome their specific challenges.

In the end, I decided to use the data to determine what type of challenge
the user is facing, and write corresponding advice for each of them by hand.
I made sure that the answers Haydn gives still use the data in some way, but
the most important part wasn't really possible to automate (at least for me).

## LLM Usage

This wiki was entirely hand-written by me, however I did make use of Claude Code
for the development.

I mostly used Claude Code as an evaluator, e.g.:

1. I finish a page for the website.
2. I run Streamlit and test it myself.
3. If it looks alright, I tell Claude to analyse it to see if it can find
errors that I can't.
4. If there are small errors like formatting, I tell it to just fix it.
5. If there are major structural issues, I try to fix it myself.
6. If I genuinely just can't figure out how to fix something I tell Claude
to copy the file and fix it, so I can implement those changes in the original
file and understand how it should actually work.

Examples of *minor* changes:

- Claude recommends using `st.warning()` instead of `st.markdown()` to
make the page nicer.
- Claude recommends I use `textwrap.dedent()` to make the responses of Sir
Haydn fit inside the chatbox.
- Claude helps me keep the names and positions of the sidebar links consistent
across all the pages

For most of the website pages, I only went down to step 4. Except for the
"Chat with Sir Haydn" page, which I needed major help for. This is pretty
obvious, the page file is over-commented and seems AI-generated, I'm not gonna
attempt to hide it: generally speaking, if a function has a comment with three
quotes right under the declaration, it was probably written by Claude.

Here are the places with major LLM input:

### Chat With Sir Haydn

**Claude**:

- Multi-challenge support
  - In case the user talks about multiple challenges in one message. I first
    tried to combine the statistics for each challenge and give the result in
    one big reply, but this approach was too complicated as I would have to
    write different messages for all challenge combinations (~6! cases).
  - I decided to ask Claude for help, and it generated the method I'm using
    now, which recognizes the challenges and makes the user choose the order of
    replies.
- Dialog stages logic
  - e.g. greeting -> priority selection -> analysis -> end
- Error handling
- Text To Speech voice
  - I tried to do it with `pyttsx3` by myself, but the voice sounded
    horrible, since I'm on Linux I didn't have alternatives. So I
    asked Claude how to switch over to `edge-TTS` instead and just followed those
    instructions.

**Me**:

- Basic question-answer logic
- All the strings
  - Haydn's answers, keywords, etc.
- UI design
- NLTK implementation (thank you NLP course)
- Intent classification
  - (redirect to other pages if user isn't looking for advice)
- Voice recognition

### The Wiki

Like I said above, all the text was written by me. But I realised that the wiki
had no pictures at all, so I had Claude generate some graphs in a Jupyter
notebook. These are the graphs in the [[Statistical Analysis]] page.

### Guidance and Documents

I uploaded all the lecture documents to Claude so when I had a question about
the requirements or the project I could just ask Claude to find the correct
document and cite that for me.

This made development a lot more efficient, as I didn't have to stop and dig
through slides and/or lecture recap docs.
