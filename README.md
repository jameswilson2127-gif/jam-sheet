# Jam sheet

A hands-free screen for guitar jams. Sing, and within a few seconds it shows which easy open chord to play and where to put the capo, changing as you sing. This runs on the phone and needs no key.

With a Gemini key it also looks up the song and shows its lyrics with that song's chords.

## Use it

1. Open the page in Chrome over `https`, tap **Start singing** and allow the microphone.
2. For lyrics, open **Setup** and add a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey) and choose the main singing language. The key is kept only in that browser, never in this repo.

Say "next song" or "wrong song" to change song without touching the screen.

A free Exa or Tavily key in Setup is optional and raises the search limit.

Without a Gemini key you still get chords, but lyrics only rarely.

If songs are missed, open **Setup → What it heard** to see what each step found.

## Host it on GitHub Pages

Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`. On a free GitHub plan the repo must be public.

## How it works

Everything is in `index.html`. There is no build step and no server.

- **Identifying the song:** each clip goes to Google's speech-to-text model and a small Gemini model, with larger ones kept for hard clips so a free key lasts longer. Guesses are checked against the real lyrics. An unproven match is marked "Best guess".
- **Live chords:** the sung notes give the key, then the app keeps picking the easy chord that fits the last few notes. They fit the melody and may differ from the record.
- **Lyrics:** [LRCLIB](https://lrclib.net), a free community database
- **Song chords:** a web search ([Tavily](https://tavily.com) or [Exa](https://exa.ai), no key needed for light use) looks for a chord sheet. Open-chord sheets are used as written with their capo; others are converted to open shapes. The sheet is linked under the lyrics. If none lines up, Gemini works the chords out.
- **Following the singing:** with a Gemini key the mic stays on, and a short clip every 10 seconds or so checks the place in the song or catches a new one. Without a key it uses the browser's speech recognition.
- **Noise:** the app learns the room's background sound and removes steady noise before recognition.
- **Capo:** the − and + buttons keep the sound the same and change the chord shapes.

Lyrics are fetched while the app runs and are not stored in this repo. The built-in demo is "Amazing Grace" (1779).
