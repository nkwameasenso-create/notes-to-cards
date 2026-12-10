# Notes to Cards

A study tool for my Claude Student Build. Paste class notes and Claude turns them into flip flashcards and a multiple-choice quiz with a score.

## Links
- Live app (open while signed in to claude.ai): https://claude.ai/artifact/5sN96eka9hazU9DXo7orKa
- Photos of the build: PASTE YOUR PHOTOS LINK HERE
- Demo video of me using it: PASTE YOUR VIDEO LINK HERE

## What it does
1. Paste your notes into the box.
2. Click "Make my study set". Claude reads the notes and returns flashcards and quiz questions.
3. Flip through the cards, then take the quiz and see your score and an explanation for each answer.

It opens with a photosynthesis example set so you can try it straight away.

## How I built it
I described the idea to Claude, which wrote the page as a single HTML file (`index.html`) with plain HTML, CSS and JavaScript. The "ask Claude" step uses the Claude artifact runtime, so card generation only works when the page is opened as a Claude artifact. Opened from this repo directly, the example set still works.

## Run it
Open `index.html` in a browser.

## What I learned
Add 2 or 3 sentences of your own here about what was hard and what you would add next.
