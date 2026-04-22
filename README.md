# INFO 1020 – Midterm Review Jeopardy

An interactive Jeopardy-style midterm review game for **INFO 1020: Analytics II — Business Statistics & Analysis** at the University of Denver Daniels College of Business.

🎮 **Live game:** <a href="https://dataloveco.github.io/info1020-midterm-review-jeopardy/" target="_blank">here</a>

## What it is

A single-file HTML app that turns midterm review into a classroom game. Five categories × five questions scaled by difficulty ($100 easy recall → $500 synthesis + Excel calculations), built-in team scoring for up to 6 teams, and a hidden Daily Double on the memo/recommendation question.

## Running it

### In the classroom

1. Open the live URL (above) in any browser — or download `index.html` and double-click it locally.
2. Press **F11** (Windows) or **Ctrl+Cmd+F** (Mac) for full-screen.
3. Click any dollar cell to start a question. Press **Esc** to return to the board.
4. Rename teams by clicking their names in the right-hand panel.
5. Score with the +/− buttons after each question.

### On student devices

Students can open the same URL on phones or laptops for individual review practice outside of class.

## Coverage

| Category | Midterm Section | Focus |
|---|---|---|
| Know Your Rules | §1, §2, §4 | Formulas & vocabulary |
| Pick the Distribution | §2 | Binomial / Geometric / Poisson / Uniform / Negative Binomial |
| Sample Like a Pro | §3 | SRS, stratified, bias identification |
| Hit the Back of the Net | §4 | Excel-based CI construction (soccer data) |
| Coach's Decision | §4 | Interpretation, recommendations, memo writing |

## The soccer scenario

Categories 4 and 5 use the **2025 DU Men's Soccer team** as the dataset, connecting the statistical concepts to a real program that includes four INFO 1020 students (Wyatt Gray, Hudson Tate, Blake Wheeler, and Andreas Strømme, all redshirt freshmen in 2025). The companion Excel workbook (`DU_MensSoccer_2025_CI_Dataset.xlsx`) is referenced in several $400 and $500 questions — students open it during gameplay to compute CIs.

## Editing questions

Questions live in the `QUESTIONS` object near the top of the `<script>` section in `index.html`. Each entry is keyed by `"categoryIndex-valueIndex"` (both 0-indexed):

```js
"3-2": {                   // Category 4 (index 3), $300 (index 2)
  q: "Your question HTML",
  a: "Your answer HTML"
}
```

Inline HTML like `<strong>`, `<em>`, `<br>`, and tables all work inside the `q` and `a` strings. The Daily Double is flagged with `dailyDouble: true` — move it to any question by moving that flag.

## Tech

- Pure HTML + CSS + JavaScript — no build step, no dependencies, no tracking.
- Runs fully offline once loaded.
- ~900 lines total, inlined for portability.

## License

Created for educational use at the University of Denver. Feel free to fork and adapt for other courses.

---

*Built by Jasmine Walker Motupalli, Instructor · Daniels College of Business · Spring 2026*
