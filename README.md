# Dimag Wali Larki (دماغ والی لڑکی)

A mobile-first Urdu & English multiplayer word game (Location, Thing, Animal, Place) that runs directly in the browser with no backend required.

## What Was Improved

- **Multiplayer Connection Fixes**: Uses a unique 4-character alphanumeric room code (over 1 million combinations instead of ~1,000), automatic `JOIN_REQ` retry every 2.5s until confirmed, periodic host `ROOM_STATE` broadcast in the lobby, SSE + 2s JSON polling fallback, and `?room=XXXX` auto-fill links for WhatsApp invites.
- **Location Name Category**: Replaced City Name (`شہر کا نام`) with Location Name (`مقام کا نام`).
- **First-to-Finish Round Stop**: Removed the 60-second countdown. A live stopwatch runs until the first player finishes all 4 answers and taps **DONE**. Everyone's inputs immediately lock with a notification showing who finished first.
- **Shareable Winner Card**: Generates a downloadable PNG winning screenshot card via HTML5 Canvas on the podium screen, with native image share support and WhatsApp text sharing.

## Run Locally

Open `index.html` in any modern browser.
