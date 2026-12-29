# SRPC Prep

A free, phone-friendly training log and 36-week preparation plan.

## Version 3 updates
- Structured strength logging: add multiple exercises and record sets, reps and working weight (kg) for each.
- Strength performance summary shows the best recorded working weight for each exercise.
- Other activity logging supports walking, cycling, mobility/stretching, swimming and other conditioning, with duration and optional distance.
- Progress screen includes strength and other-session counts and a more detailed recent activity history.
- Existing march, run, GPS, programme, and local backup features are retained.

## Data and privacy
All training records are stored in browser local storage on the device. They are not automatically synced to iCloud or another device. Export a JSON backup regularly from Settings & Data. Keep using the same published website address and browser to retain existing records when updating the app.

## Hosting
Upload `index.html` to the same GitHub Pages repository/site you used for Version 2. Replace the old `index.html`; do not change the site address. Then reload the site in Safari. The app can be added to the iPhone Home Screen from Safari using Share → Add to Home Screen.

GPS tracking requires HTTPS and location permission.

## Training note
This is a personal preparation framework. Confirm current aptitude requirements with 4/73 and adjust training based on recovery and symptoms.

## Version 3.2 updates
- Selecting **Log this day** for either strength day now pre-fills all planned exercises, sets and reps.
- Each exercise has separate target-weight and actual-weight fields. Target weight carries forward the most recent recorded working weight for that exercise; if there is no previous entry, the target is left blank rather than guessing a safe load. All fields remain editable.
- Progress & Performance now includes deadlift and shoulder-press progression graphs based on actual recorded working weights.
- Recent activity now provides a Delete button for every logged record, with a confirmation prompt. Deleting a GPS-tracked march also removes its associated saved route points.
- Existing local storage key (`srpcPrepData`) is unchanged to preserve compatibility with existing logs.
