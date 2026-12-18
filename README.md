# Panel Listening Lab

A one-page daily English practice for listening to real panel discussions: listen to a short clip, tally what you missed, reuse three phrases, then answer three questions aloud.

- Clips play from YouTube; no video or transcript is stored here.
- Progress stays in the browser (`localStorage`). Recordings stay in memory and disappear when the page closes.
- Finishing a day checks in that date. The check-in calendar is stored separately, so it survives weekly content changes. It does not sync between devices.
- To change the weekly content, edit `data.js` and give each day a new `id`.
