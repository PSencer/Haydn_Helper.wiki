# Website

Created using `Streamlit`.

## Layout

As of now (27.11.2025), it's just the home/about page with a small description
of the app and it's goals. There's also a picture of Joseph Haydn, who this app
is named after. There's a sidebar that will be used for navigation in the
future, but right now it just displays info about me.

The sidebar now also includes a prototype navigation button, and a button
that will download the dataset that I used.

### Interactables

Under the about section there's an interactable section with two dropdown menus:
one for skill level and one for challenge. When a user picks an option for each
of these, 2 elements will get displayed:

1. A short sentence about the ratio of other users at their skill level who are
also struggling with this specific challenge.
2. A `matplotlib.pyplot` graph showing how much of an effect that specific
problem has on other metrics that people use to measure improvement.

These are meant to be a little "trial" of the capabilities of Haydn Helper.
