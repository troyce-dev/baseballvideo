# Film Room

A coaching app for baseball and fastpitch softball. Record or drop a 2–10 second clip for each player under **Pitching**, **Hitting** or **Defense**. You get mechanics feedback, a target-position overlay, drills and a four-week plan, plus weekly then-vs-now comparisons and a printable infographic PDF.

## Using it

The app is a single page, `index.html`. It runs as a Claude artifact, which provides:

- **Saved data** (`db`): players, clips and feedback, kept in sync between phone and computer
- **File storage** (`assets`): clip videos and still frames
- **Claude** (`sample` with images): analysis of the still frames
- **Downloads**: saving the PDF reports

Outside Claude the page still loads, but it can't save, analyze or download anything.

## Features

- Add a roster by pasting from a spreadsheet, choosing a CSV/text file, or taking a photo of a printed roster
- A Pitching / Hitting / Defense tab in each player's folder, with a big Record button for use on the field
- 6 still frames pulled from each clip and labeled by phase (stance, load, contact, …)
- Numbered fixes with short phrases to say to the player, strengths, drills with reps, a 4-week plan and scores out of 10
- Earlier vs now vs target-position stills, plus matched frames for each phase across weeks
- Progress against the previous clip (improved / still working on / new to watch)
- An infographic PDF for each player, and a team PDF with a page per player and category

## Filming tips

Film from the side (the open side for pitchers and hitters), with the whole body in frame and the phone held still. Keep clips to 2–10 seconds.
