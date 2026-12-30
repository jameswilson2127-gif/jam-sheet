# Jam sheet

A hands-free screen for guitar jams. It listens to the singing, works out the song, and shows the lyrics with easy open chords above the words. The page follows the singers and listens again when the song changes.

## Use it

1. Open the page in Chrome over `https`.
2. In **Setup**, add a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey) and choose the main singing language. The key is kept only in that browser, never in this repo.
3. Tap **Start listening** and allow the microphone.

Say "next song" or "wrong song" to change song without touching the screen.

An AudD token is optional. AudD is a paid business service; without a token the app uses only its few free daily lookups.

Without a Gemini key, recognition is much weaker and there are no chords.

If songs are missed, open **Setup → What it heard** to see what each step found.

## Host it on GitHub Pages

Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`. On a free GitHub plan the repo must be public.

## How it works

Everything is in `index.html`. There is no build step and no server.

- **Identifying the song:** each clip goes to Google's speech-to-text model and a small Gemini model, with larger ones kept for hard clips so a free key lasts longer. Guesses are checked against the real lyrics. An unproven match is marked "Best guess".
- **Lyrics:** [LRCLIB](https://lrclib.net), a free community database
- **Chords:** written by Gemini, then moved in code to the easiest open shapes with a capo suggestion. Some will be wrong.
- **Following the singing:** the browser's own speech recognition, matched against the lyrics

Lyrics are fetched while the app runs and are not stored in this repo. The built-in demo is "Amazing Grace" (1779).
