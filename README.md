# Jam sheet

A hands-free screen for guitar jams. It listens to the singing, works out the song, and shows the lyrics with easy open chords above the words. The page follows the singers and listens again when the song changes.

## Use it

1. Open the page in Chrome over `https`.
2. In **Setup**, add a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey) and choose the main singing language. The key is kept only in that browser, never in this repo.
3. Tap **Start listening** and allow the microphone.

Say "next song" or "wrong song" to change song without touching the screen.

Without a key it shows lyrics only, and only finds songs whose title is in the words being sung.

## Host it on GitHub Pages

Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`. On a free GitHub plan the repo must be public.

## How it works

Everything is in `index.html`. There is no build step and no server.

- **Identifying the song:** short audio clips go to Gemini
- **Lyrics:** [LRCLIB](https://lrclib.net), a free community database
- **Chords:** written by Gemini, then moved in code to the easiest open shapes with a capo suggestion. Some will be wrong.
- **Following the singing:** the browser's own speech recognition, matched against the lyrics

Lyrics are fetched while the app runs and are not stored in this repo. The built-in demo is "Amazing Grace" (1779).
