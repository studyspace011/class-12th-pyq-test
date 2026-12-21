# VAID | Class 12th PYQ Test Series 📚💀

> 11 years of Class 12th PYQs, chapter tests, full mocks and notes with analysis.
> Basically everything your teacher said "you'll find this useful someday" about, but in one tab.

A tiny, mobile-first, no-backend website. No framework, no build step, no `npm install` that takes 40 minutes and 800MB. Just one `index.html`, some JSON, some PDFs, and vibes.

---

## 🧠 What even is this

VAID is a study site for Class 12th students. You pick a subject, pick a test, suffer for a bit, and get a result screen that is *brutally* honest about it.

**Subjects (out of the box):** History, Geography, Home Science, Hindi, English.
(Want more? See [Adding a subject](#-adding-a-subject). It's one line. Yes, one.)

### Features

| Feature | What it does | Sarcasm level |
|---|---|---|
| **PYQs by Year** | One test per year. Go back in time and fail in 2015. | 🌶️🌶️ |
| **By Chapter** | All questions of a chapter, mixed from every year. | 🌶️ |
| **Full Mock (boss fight)** | Timed, with negative marking. Yes, it hurts. | 🌶️🌶️🌶️ |
| **Notes** | One PDF per subject: notes + 11-year PYQ analysis + suggestions. View or download. | 🌶️ |
| **The Verdict** | Score, accuracy, avg time per question, a donut chart, chapter-wise bars and "brutally honest notes". | 🌶️🌶️🌶️🌶️ |
| **Your Stats** | All your past tests, a glow-up (or downfall) tracker, subject-wise averages. | 🌶️🌶️ |
| **Study buddy** | A little SVG bean that changes with the time of day. Tap it. It hops. | 0, it's wholesome |
| **Streak** | Counts consecutive days you showed up. Miss a day, the streak dies. Like your motivation. | 🌶️ |

Other stuff that works: question palette, mark-for-later, clear answer, auto-submit when time runs out, shuffled questions and options, mobile-friendly pill nav, link preview card for WhatsApp/Twitter.

---

## 📁 Folder structure

```
your-repo/
├── index.html              # the whole app. yes, all of it.
├── logo.jpg                # your logo (falls back to a "V" if missing)
├── og-preview.png          # link preview card image (1000 x 500)
├── questions/
│   ├── manifest.json       # list of every question file. forget this = nothing loads
│   ├── history/
│   │   ├── pyq/
│   │   │   ├── 2015.json
│   │   │   └── ...
│   │   ├── chapter/
│   │   │   └── ch1.json
│   │   └── mock/
│   │       └── full-mock-1.json
│   ├── geography/ ...
│   ├── home-science/ ...
│   ├── hindi/ ...
│   └── english/ ...
└── notes/
    ├── notes.json          # which PDF belongs to which subject
    └── history-notes-analysis.pdf
```

The data (questions + PDFs) is **not** included. The app is the stage, you bring the performers.

---

## 🚀 Running it

### On your laptop

Do **not** just double-click `index.html`. Browsers block `fetch()` on `file://`, so you'll get a very dramatic "files ghosted us" error. Run a tiny server instead:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

### On GitHub Pages (free, no credit card, no drama)

1. Push everything to a GitHub repo.
2. Go to **Settings → Pages**.
3. Source: your main branch, root folder.
4. Wait a minute. Open the link. Flex.

---

## 🧾 Question files (the important part)

### 1. `questions/manifest.json`

The app doesn't scan folders (browsers can't). You list every file here:

```json
{
  "files": [
    "history/pyq/2015.json",
    "history/pyq/2016.json",
    "history/chapter/ch1.json",
    "history/mock/full-mock-1.json"
  ]
}
```

**Added a file but it's not showing?** You forgot the manifest. Everyone forgets the manifest. It's a rite of passage.

### 2. How the app figures out subject and type

- **Subject** = `"subject"` field in the file, or the **first folder name** (`history`).
- **Type** = `"type"` field in the file, or the **second folder name** (`pyq`, `chapter`, `mock`).
- If the type or path contains `mock` → it's a mock. Contains `pyq` → it's a PYQ. Anything else → chapter questions.
- Subject keys are lowercased and spaces become hyphens (`Home Science` → `home-science`).

### 3. A PYQ file

```json
{
  "year": 2024,
  "questions": [
    {
      "question": "Who signed the Treaty of Westphalia?",
      "options": ["Option A", "Option B", "Option C", "Option D"],
      "answer": 1,
      "chapter": "Modern State System",
      "explanation": "Optional, but your future self will thank you."
    }
  ]
}
```

- `answer` is the **index** of the right option, starting from **0**. So `1` means the second option. Yes, computers count weird.
- `chapter` is what powers the chapter-wise bars and the "By Chapter" tab. No chapter = it gets filed under "General".
- `explanation` shows up in the review section after the test.
- `marks` (optional) = marks for a correct answer. Default is `1`.

### 4. A mock file

```json
{
  "title": "Full Mock 1",
  "time_minutes": 60,
  "negative_marking": 0.25,
  "questions": [ ... same format as above ... ]
}
```

### 5. Chapter files

Same as PYQ files, just put them under `chapter/`. Or skip them completely: the **By Chapter** tab already builds chapters from the `chapter` field of your PYQ questions.

---

## 📝 Notes PDFs

Put the PDFs in `notes/` and map them in `notes/notes.json`:

```json
{
  "history":   { "notes": "history-notes-analysis.pdf" },
  "geography": { "notes": "geo-notes.pdf", "analysis": "geo-pyq-analysis.pdf" },
  "hindi":     "hindi-notes.pdf"
}
```

- Only `notes` → shows as **Notes + 11-year PYQ analysis** (one PDF doing everything).
- `notes` + `analysis` → two separate cards.
- Plain string (`"hindi": "file.pdf"`) also works.
- Full `https://...` links work too.

The site actually **checks** if the PDF exists before showing the buttons. If the file is missing (or the host returns an HTML 404 page pretending to be a PDF), you get "Not uploaded yet 😭 plz be patient" instead of a broken download. If the check itself fails because of network, it shows the buttons anyway. We're optimistic like that.

> ⚠️ The 11-year PYQ analysis and the suggestions live **inside your PDF**. The app doesn't compute them from the question files. It does give a per-test analysis after every test though.

---

## 🎮 How scoring works (so nobody says "bro that's rigged")

| Test type | Time | Negative marking |
|---|---|---|
| PYQ (by year) | 45 sec × number of questions | ❌ none |
| By Chapter | 45 sec × number of questions | ❌ none |
| Full Mock | `time_minutes` from the file | ✅ −0.25 per wrong answer |

- Correct answer = `marks` (default 1). Skipped = 0.
- Timer hits zero → test auto-submits. No "5 more minutes pls".
- Questions are **shuffled every time**. Options too, except questions that have things like "all of the above" / "none of the above" / "both" (and the Hindi versions of those), because shuffling those would be a crime.
- Mock negative value is `NEG = 0.25` in the code. The `negative_marking` field in the mock file is only displayed, it doesn't change the maths. (Change `NEG` in `index.html` if you want different pain.)
- Results are saved in your browser's `localStorage` (last 200 tests). No account, no server, no cloud, no stalking. Clear your browser data and they're gone forever.

---

## 🎨 Make it yours

Everything lives in `index.html`. Search for these:

| Want to change | Look for |
|---|---|
| Brand name, tagline, logo file | `const CFG = { brand: ..., tagline: ..., logo: ... }` |
| Subjects | `const SUBJECTS = [...]` |
| Negative marking | `const NEG = 0.25` |
| Seconds per question | `const SECONDS_PER_Q = 45` |
| Colours | the `:root{ ... }` block at the top of `<style>` (`--gold`, `--amber`, `--brown`, `--bg`...) |
| Greetings from the study buddy | `const GREET = {...}` |
| Contact info (WhatsApp / email) | the `About VAID` modal in the HTML |
| All the sarcastic text | search for the string. It's all plain English now. Go wild, or go soft. |

### ➕ Adding a subject

In `SUBJECTS`, add a line:

```js
{ key: "political-science", name: "Political Science", icon: "landmark" },
```

Then create `questions/political-science/...` and add the files to the manifest. The `key` must match the folder name (lowercase, hyphens).
Available icons: `landmark`, `globe`, `leaf`, `pen`, `type`, `book`.

---

## 🖼️ Link preview card (the Twitter/WhatsApp flex)

The `<head>` already has Open Graph + Twitter tags. You need to:

1. Add `og-preview.png` (1000 × 500) to the root.
2. Update these tags to your **actual** site URL (they currently point to `https://studyspace011.github.io/vaid/`):
   - `<link rel="canonical">`
   - `og:url`, `og:image`, `og:image:secure_url`
   - `twitter:image`
3. If the preview doesn't update, that's the platform caching it. WhatsApp and X remember things forever, unlike your students.

---

## 🛠️ Troubleshooting (a.k.a. "why is it broken")

| Problem | Probably because |
|---|---|
| "Some files ghosted us" at the top of home | A file in the manifest has the wrong path, or the JSON is broken. The error tells you which file. |
| Subject shows `0 questions to survive` | File not in `manifest.json`, or the folder name doesn't match the subject key. |
| `JSON is cooked` error | A trailing comma, a missing quote, or unescaped quotes inside Hindi text. Escape them with `\"` or use `'` instead. |
| Nothing loads on my laptop | You opened the file directly. Use the `python3 -m http.server` thing above. |
| PDF says "Not uploaded yet" but it's there | Filename mismatch, wrong path, or a case-sensitivity issue. GitHub Pages cares about capital letters. Your laptop doesn't. Unfair, but true. |
| A PYQ shows up as "undefined" | Missing `"year"` field in that file. |
| Mock isn't showing | Its path/type doesn't contain `mock`, so it was treated as chapter questions. |
| Logo is just a "V" | `logo.jpg` is missing or misnamed. It's the fallback, not a bug. |
| Results vanished | Browser data was cleared, or you switched browser/device. Everything's stored locally. |

---

## 🧩 Tech stuff (for the nerds)

- Vanilla HTML + CSS + JS in a single file. No dependencies, no build.
- Charts (donut, bars, trend line) are plain SVG/CSS.
- Fonts: Playfair Display + Inter from Google Fonts (with safe fallbacks).
- Storage keys: `vaid_results`, `vaid_streak` (both in `localStorage`).
- Respects `prefers-reduced-motion`, so the fancy animations chill out for people who want that.
- Works best on mobile, because that's where students actually are (instead of studying).

---

## 🤝 Contact

Suggestions, corrections or study material? Use the **About** button in the app.
WhatsApp: **+91 79 7901 6680** · Email: **studyspace.ba@gmail.com**
I'll try to help, assuming life lets me 🌚

---

*made with chaos + caffeine · **VAID***
