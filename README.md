# Film Room

A coaching app for baseball and fastpitch softball. Record or drop a 2–10 second clip for each player under **Pitching**, **Hitting** or **Defense**. You get mechanics feedback, a target-position overlay, drills and a four-week plan, plus weekly then-vs-now comparisons and a printable infographic PDF.

## Using it

`index.html` runs in two ways and picks the right one on its own.

### Inside Claude (as a Claude artifact)

Open the Film Room artifact while signed in to Claude. Players, clips and feedback are saved with your Claude account and stay in sync between your phone and computer. Feedback uses your Claude plan; no API key needed.

### On its own (any web host, or opened from your computer)

Host the folder anywhere that serves static files, for example GitHub Pages (Settings → Pages → Deploy from branch → `main`). On your phone, use "Add to Home Screen" for one-tap access.

- **Saving:** players, clips and feedback are saved in that browser on that device (IndexedDB). Nothing is uploaded anywhere.
- **Feedback:** add a Claude API key in **Team settings** (get one at console.anthropic.com). The key stays in that browser and is sent only to Anthropic's API. Each analysis is billed to that API account (Claude Opus 5.5).
- **Moving between devices:** in Team settings, **Back up all data** saves one `.json` file. **Restore from backup** on the other device adds everything to it. Data doesn't sync on its own in this mode.
- **PDFs** download straight to the device.

Opening `index.html` by double-clicking it also works, but browsers treat local files strictly, so hosting it (GitHub Pages, or `python3 -m http.server` in this folder) is more reliable.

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
