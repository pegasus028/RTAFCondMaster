# ✈ RTAF Conditional Master

An interactive, single-file web game for drilling **CEFR B2 conditional sentences** (1st, 2nd, 3rd) in a **Royal Thai Air Force finance** context — MRO contracting, allied logistics cost-sharing, and asset depreciation.

Zero dependencies, zero build step. One `index.html` you can drop on GitHub Pages, a shared drive, or a classroom laptop with no internet (fonts degrade gracefully to system serif/sans).

---

## Play it

Once deployed: `https://<your-username>.github.io/rtaf-conditional-master/`

Or just open `index.html` in any modern browser.

---

## Gameplay

| Mechanic | Rule |
| --- | --- |
| **Base points** | 100 for a first-try correct answer |
| **Time bonus** | +10 points per whole second left on the clock |
| **Streak multiplier** | 3 in a row → ×1.2 · 5 → ×1.5 · 10 → ×2.0 |
| **Forgiveness (2nd try)** | First miss pauses the clock, shows a 💡 grammar clue, and gives one more attempt worth a flat **50 points** (streak resets, no time bonus) |
| **Second miss / timeout** | Correct answer is revealed in green, then the game advances |

Twenty questions per round, options shuffled every time.

---

## Features beyond the base spec

**Modes and setup**

- **Four difficulty levels** — Recruit (25 s), Officer (15 s, standard), Ace (10 s), and **Practice** (no timer, for teaching and low-anxiety review).
- **Duty-area filter** — drill only MRO, only Logistics, only Asset, or all twenty.
- **"Drill My Mistakes"** — after a round, replay only the items you missed or needed two tries on.

**During play**

- **Keyboard play** — `1`–`4` to answer, `Enter` / `Space` to start or replay. Fast enough for a whole class racing on laptops.
- **Fair-play pause** — the countdown freezes if the tab loses focus and resumes when you return.
- **Audio feedback** — synthesised via the Web Audio API (no asset files): distinct cues for first-try correct, second-try correct, wrong, streak milestones, final five-second ticks, and round completion. Mutable, and the setting is remembered.
- **Live score animation**, colour-shifting timer bar (gold → amber → red), and a question progress bar.

**Results and teaching value**

- **Rank system** — Pilot Officer through Air Chief Marshal of Grammar, based on accuracy.
- **Accuracy breakdown by conditional type** (1st / 2nd / 3rd) — instantly shows *which* form a learner is weak on, which is the whole point of the exercise.
- **Accuracy breakdown by duty area** (MRO / Logistics / Asset).
- **Full answer review** — every question, what happened, the correct clause, and the grammar rule, in one printable list.
- **Personal best leaderboard** — top 5 scores kept in `localStorage` with mode and date; your new entry is highlighted.
- **Average response time** per question.

**Craft**

- **Light / dark theme toggle**, remembered between sessions.
- **Accessibility** — semantic buttons, `aria-live` regions announcing correct/incorrect, visible focus rings, `aria-pressed` on all toggles, and full `prefers-reduced-motion` support.
- **Mobile-first responsive** layout down to small phones; a print stylesheet so the review screen prints cleanly as a worksheet.
- **Safe storage wrapper** — the app works normally in private-browsing or storage-blocked environments.
- No `eval`, no external JS, all user-facing strings HTML-escaped.

---

## Repository layout

```
index.html                    the entire application (HTML + CSS + JS)
questions.json                the question bank, kept as a readable source of truth
.github/workflows/deploy.yml  GitHub Pages deployment
LICENSE                       MIT
```

`questions.json` is not fetched at runtime (so the file works from `file://`); it mirrors the `QUESTIONS` array inside `index.html`. If you edit the bank, update both.

---

## Deploy to GitHub Pages

```bash
cd rtaf-conditional-master
git init
git add .
git commit -m "RTAF Conditional Master"
git branch -M main
git remote add origin https://github.com/<your-username>/rtaf-conditional-master.git
git push -u origin main
```

Then in the repository: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

The included workflow publishes on every push to `main`. The first deploy takes about a minute; the URL appears under the Actions run and in Settings → Pages.

> Prefer no Actions? Choose **Source: Deploy from a branch → `main` / `(root)`** instead — the app is static, so that works too. You can then delete `.github/workflows/deploy.yml`.

---

## Adding or editing questions

Each item follows this shape:

```json
{
  "scenario": "MRO",
  "prompt": "If you update the proposal with the fixed exchange rate, ___ [1st]",
  "correct": "I will forward it for approval.",
  "distractors": ["I would forward it...", "I would have forwarded it...", "I forwarded it..."],
  "clue": "The 1st conditional describes a real future possibility. Use 'will + base verb'."
}
```

- `___` renders as a highlighted blank.
- The `[1st]` / `[2nd]` / `[3rd]` tag is stripped from the displayed sentence and shown as a badge — it also drives the by-type accuracy report, so keep it accurate.
- `scenario` may be any string; add a label for it in the `SCENARIO_LABEL` map and a button in the Duty Area filter to make it selectable.

Paste new items into the `QUESTIONS` array in `index.html` (and `questions.json` to keep them in sync). The game adapts automatically to any question count.

---

## Classroom notes

- **Practice mode + a duty-area filter** turns the app into a targeted mini-lesson: e.g. "Asset only, no timer" for a first pass on third conditionals.
- The **review screen prints cleanly** — run a round, print the review, and you have a personalised worksheet with each learner's errors and the matching rule.
- The **by-type accuracy bars** are the fastest diagnostic in the app: a learner at 100% on 1st and 40% on 3rd needs one specific lesson, not twenty more questions.

---

## License

MIT — see [LICENSE](LICENSE).
