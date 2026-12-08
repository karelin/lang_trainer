# Lang Trainer — PL · EN · BE Phrasebook & Trainer

A single-file static web app for learning Polish, with every phrase bridged across English and Belarusian so learners can anchor new vocabulary in a language they already know.

---

## Running the app

The app fetches `data/phrases.json` at runtime, so it must be served over HTTP — opening `phrasebook.html` directly as a `file://` URL will fail.

**Python (quickest):**
```bash
python -m http.server 8080
# → open http://localhost:8080/phrasebook.html
```

**Node.js:**
```bash
npx serve .
```

**VS Code:** right-click `phrasebook.html` → *Open with Live Server*.

No build step, no dependencies, no npm install.

---

## Features

### Browse
- Three-column table: Polish · English · Belarusian
- Live search across all three language columns and notes
- Category filter dropdown (populated from data)
- Per-language column toggles (PL / EN / BE) — hide any column to self-test
- Expandable notes on individual rows
- Rows with unverified data are flagged with an amber left stripe (`needs_review: true`)
- Text-to-speech buttons on every phrase cell; voices are detected at runtime — the Belarusian button is hidden automatically on devices where no Belarusian voice is installed

### Flashcards — SM-2 spaced repetition
- Four direction modes: PL → EN, EN → PL, PL → BE, BE → PL
- SM-2 algorithm: each card tracks `repetitions`, `interval` (days), and `easeFactor`
- Four-level verdict: **Again** / **Hard** / **Good** / **Easy** (quality 1 / 3 / 4 / 5)
- Predicted next interval shown on each verdict button before you tap
- Cards with `needs_review: true` are excluded from flashcard decks by default
- Due cards (overdue first) queued ahead of new cards; "All caught up" screen when nothing is due, with time-until-next-review
- Session stats bar: due · new · mastered (≥ 21-day interval)
- Text-to-speech on both card faces
- Progress stored in `localStorage` keyed by `phraseId:from-to` direction

### Localisation
- UI language selector in the header: **PL / EN / BE**
- All controls, labels, button text, and status messages are translated
- Preference saved in `localStorage`

---

## Project structure

```
data/
  phrases.json          300 phrase entries across 5 categories
phrasebook.html         Single-file app — HTML + CSS + JS, no build step
CLAUDE.md               Data schema, language rules, contributor guide
README.md               This file
```

---

## Data

### Counts (current)

| Category | Phrases | Subcategories |
|---|---|---|
| `travel` | 120 | transport, directions, accommodation, airport, plane, train, bus, misc |
| `time` | 70 | weekdays, months, holidays |
| `body_health` | 60 | symptoms, pharmacy, doctor, hospital |
| `misc` | 30 | housing |
| `nature` | 20 | geography |
| **Total** | **300** | |

72 entries are fully verified (`needs_review: false`); 228 are flagged for human review and excluded from flashcard quizzes by default.

### Entry schema

```jsonc
{
  // required
  "id":       "travel_transport_001",   // <category>_<NNN>
  "pl":       "Gdzie jest dworzec kolejowy?",
  "en":       "Where is the train station?",
  "be":       "Дзе знаходзіцца чыгуначны вакзал?",
  "category": "travel",

  // optional
  "subcategory":  "transport",
  "level":        "A1",                 // CEFR level
  "be_lacinka":   "Dzie znachodzicca…", // Belarusian in Łacinka — omit if uncertain
  "pl_ipa":       "...",                // Polish IPA — omit if uncertain
  "notes":        "Usage note.",
  "tags":         ["formal"],

  // data-quality gate
  "needs_review": true                  // true whenever any field is uncertain
}
```

Full field rules, language orthography guidelines, and the `needs_review` policy are documented in [`CLAUDE.md`](CLAUDE.md).

---

## Contributing

1. Pick a category file under `data/` (currently one file: `data/phrases.json`).
2. Assign a unique `id` following the `<category>_<NNN>` pattern.
3. Fill `pl`, `en`, `be`, `category`.
4. Add `be_lacinka` only when you are confident in the Łacinka form.
5. If **any** field is uncertain — especially Belarusian orthography — set `"needs_review": true`.
6. Never remove a `needs_review: true` flag without independent verification.

### Language rules (summary)

- **Polish:** always use full diacritics (`ą ć ę ł ń ó ś ź ż`).
- **Belarusian `be`:** Cyrillic, Narkamauka orthography (official post-1933 standard). Key marker: аканне reflected in spelling (`вада`, not `вода`).
- **Belarusian `be_lacinka`:** standard Łacinka (Kipel/BNR 1962 convention). Omit the field rather than guess; do not romanise Cyrillic letter-by-letter.

See [`CLAUDE.md`](CLAUDE.md) for the full reference.

---

## References

- Belarusian orthography: *Правілы беларускай арфаграфіі і пунктуацыі* (2008)
- Łacinka standard: Kipel & Kipel, *Byelorussian-English Dictionary* (1988) appendix; [jiaslonak.org](https://jiaslonak.org)
- Polish IPA: Morciniec & Prędota, *Podręczny słownik fonetyczny*; Polish Phonology (Wikipedia)
