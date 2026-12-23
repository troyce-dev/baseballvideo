# Film Room

A coaching app for baseball and fastpitch softball. Record or drop a 2–10 second clip for each player under **Pitching**, **Hitting** or **Fielding**. Keep several teams and levels, and grade tryout groups. You get mechanics feedback, a target-position overlay, drills and a four-week plan, plus weekly then-vs-now comparisons and a printable infographic PDF.

## Using it

`index.html` runs in two ways and picks the right one on its own.

### Inside Claude (as a Claude artifact)

Open the Film Room artifact while signed in to Claude. Players, clips and feedback are saved with your Claude account and stay in sync between your phone and computer. Feedback uses your Claude plan; no API key needed.

### On its own (any web host, or opened from your computer)

Host the folder anywhere that serves static files, for example GitHub Pages (Settings → Pages → Deploy from branch → `main`). On your phone, use "Add to Home Screen" for one-tap access.

- **Saving:** players, clips and feedback are saved in that browser on that device (IndexedDB). Nothing is uploaded anywhere.
- **Feedback:** tap **Connect to Claude** once on each device and paste an API key from console.anthropic.com (set a monthly spend limit there). The app tests the key, then every recorded video is analyzed automatically, and videos saved earlier can be caught up. The key stays in that browser and is sent only to Anthropic's API; never commit it to this repository. Each analysis is billed to that API account.
- **Moving between devices:** in Settings, **Back up all data** saves one `.json` file. **Restore from backup** on another device, or in the Claude version, adds everything to it. Data doesn't sync on its own in this mode.
- **PDFs** download straight to the device.

Opening `index.html` by double-clicking it also works, but browsers treat local files strictly, so hosting it (GitHub Pages, or `python3 -m http.server` in this folder) is more reliable.

## Features

- Teams tab: teams by level, then players, then their dated videos with what to work on
- Tryouts tab: add a group, film each player, and rank by hitting, pitching, fielding and overall percent; export as PDF or CSV. Coaches can type in their own grade
- Add a roster by pasting from a spreadsheet, choosing a CSV/text file, or taking a photo of a printed roster
- All / Pitching / Hitting / Fielding tabs in each player's folder, with a big Record button for use on the field
- 12 still frames per clip, zoomed in on the player and bunched around the key moment, labeled by phase (stance, load, contact, …)
- Numbered fixes with short phrases to say to the player, strengths, drills with reps, a 4-week plan and technique grades out of 100 for the player's level
- Earlier vs now vs target-position stills, plus matched frames for each phase across weeks
- Progress against the previous clip (improved / still working on / new to watch)
- An infographic PDF for each player, and a team PDF with a page per player and category

## Filming tips

Fill the frame with the player, head to feet. Use slow motion, one rep per clip, a still phone, and the same spot each week. The app's **How to film** button has the full list. Grades score visible technique only, not speed, power or results.
