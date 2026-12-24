# Jam sheet

A hands-free screen for guitar jams. It listens to the singing, works out the song, and shows the lyrics with easy open chords above the words. The page follows the singers and listens again when the song changes.

## Use it

1. Open the page in Chrome over `https`.
2. In **Setup**, add a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey) and choose the main singing language. The key is kept only in that browser, never in this repo.
3. Tap **Start listening** and allow the microphone.

Say "next song" or "wrong song" to change song without touching the screen.

Optional: an [AudD](https://dashboard.audd.io) token raises the limit on lookups by sung line and by tune.

Without a Gemini key, recognition is much weaker and there are no chords.

If songs are missed, open **Setup → What it heard** to see what each step found.

## Host it on GitHub Pages

Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`. On a free GitHub plan the repo must be public.

## How it works

Everything is in `index.html`. There is no build step and no server.

- **Identifying the song:** audio clips go to Gemini for the words and several guesses. If none is proven, AudD searches by sung line and by tune, and Gemini searches the web. A song is shown when its real lyrics fit what was heard, or when repeated guesses agree.
- **Lyrics:** [LRCLIB](https://lrclib.net), a free community database
- **Chords:** written by Gemini, then moved in code to the easiest open shapes with a capo suggestion. Some will be wrong.
- **Following the singing:** the browser's own speech recognition, matched against the lyrics

Lyrics are fetched while the app runs and are not stored in this repo. The built-in demo is "Amazing Grace" (1779).
