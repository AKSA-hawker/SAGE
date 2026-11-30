# S.A.G.E. – Student Assistant for Guided Education

A free, voice-driven study assistant with a sci-fi HUD interface. Runs in the browser on **PC and Android**. No install, no server code, no paid APIs.

## What it can do

| Say this | What happens |
|---|---|
| "Quiz me" / "quiz me on science" | 5-question voice quiz (Math, Science, GK, English). Answer "A", "B"… or say the option. |
| "Explain photosynthesis" | Reads a short explanation (Wikipedia, or full AI tutoring with a Gemini key) |
| "Define serendipity" | Dictionary definition with an example |
| "Remember mitosis is cell division" | Saves a flashcard |
| "Review my flashcards" | Asks each card; you answer by voice |
| "Start pomodoro" / "30 minute timer" | Focus timer with a spoken alert |
| "What is 15 percent of 240" | Solves spoken math |
| "Convert 5 km to miles" | Unit conversion |
| "Add task revise algebra" / "my tasks" | Study planner |
| "My progress" | Accuracy and totals |

Languages: English (India/US/UK), Tamil, Hindi, Telugu, Malayalam, Kannada (Settings).

## Run on PC

1. Open a terminal in this folder and run `python -m http.server 8000`
2. Open **http://localhost:8000** in **Chrome or Edge**
3. Click the mic and allow microphone access

(Opening index.html directly also works, but the browser may ask for mic permission every time.)

## Run on Android

Voice input needs **https**, so host the folder for free, then open the link in **Chrome for Android**:

- **Netlify Drop**: drag this folder onto https://app.netlify.com/drop
- or **GitHub Pages**: push the folder to a repo and enable Pages

Then tap ⋮ → **Add to Home screen / Install app**. It opens full screen like a normal app and works offline for everything except voice recognition, Wikipedia, dictionary and AI tutoring.

## Optional: full AI tutor (free)

Get a free key from Google AI Studio, then Settings → paste the key. The key is stored only in your browser. Without a key the assistant uses Wikipedia.

## Add your own questions

Edit the `BANK` array near the top of the `<script>` in `index.html`:

```js
{s:'Physics',q:'What is the unit of power?',o:['Watt','Joule','Newton','Pascal'],a:0}
```

`a` is the index of the correct option (0 = A).

## Files

- `index.html` – the whole app
- `manifest.webmanifest`, `sw.js`, `icon.svg` – make it installable and cached offline

## Notes

- Speech recognition works in Chrome and Edge (PC and Android). Firefox and Safari have limited support; typing always works.
- Progress, flashcards and tasks are saved in your browser (localStorage).
