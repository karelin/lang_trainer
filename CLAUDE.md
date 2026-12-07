# Lang Trainer — Polish/English/Belarusian Phrasebook & Trainer

## Project purpose

A phrasebook and spaced-repetition trainer to help English-speakers and Belarusian-speakers learn Polish. Each entry carries all three languages so learners can bridge from what they already know.

---

## Data schema

Every phrase entry is a JSON object (stored under `data/`). Required and optional fields:

```jsonc
{
  // --- required ---
  "id": "greetings_001",          // kebab-case category prefix + zero-padded index
  "pl": "Dzień dobry",            // Polish — always include all diacritics (ą ć ę ł ń ó ś ź ż)
  "en": "Good morning / Good day",// English equivalent or gloss
  "be": "Добры дзень",            // Belarusian — Cyrillic, Narkamauka orthography (see §Language rules)
  "category": "greetings",        // see §Categories

  // --- optional ---
  "be_lacinka": "Dobry dzień",    // Belarusian in Łacinka — omit rather than guess
  "pl_ipa": "d͡ʑɛɲ ˈdɔbrɨ",      // IPA for Polish pronunciation
  "notes": "Formal; used until ~18:00.", // usage, register, regional notes
  "cognates": ["be"],             // languages where this is a near-cognate (aids recall)
  "tags": ["formal", "time-bound"],

  // --- data-quality gate ---
  "needs_review": false           // set true whenever a field value is uncertain (see §Integrity rules)
}
```

### Field rules

| Field | Rule |
|---|---|
| `pl` | Must include full Polish diacritics. Never substitute bare ASCII (e.g. `dzien` for `dzień`). |
| `be` | Cyrillic, Narkamauka (academic standard). Do **not** use Taraškievica variants without a note. |
| `be_lacinka` | Łacinka transcription of `be`. Omit the field entirely if uncertain — do not guess. |
| `pl_ipa` | Standard Polish IPA. Omit rather than approximate. |
| `notes` | Plain text. Mention register (formal/informal), gender agreement requirements, regional variation. |
| `needs_review` | Defaults to `false`. See §Integrity rules. |

---

## Integrity rules — `needs_review` flag

**Never silently emit an uncertain translation.** If any field value is derived from machine translation, is a best-guess, or has not been verified against a native-speaker source or authoritative reference, set `"needs_review": true` on the whole entry.

Situations that require `needs_review: true`:
- Any field generated or suggested by an LLM (including Claude) without human verification
- Belarusian text that may mix Narkamauka with Taraškievica unknowingly
- `be_lacinka` values that were computed rather than sourced
- Polish entries where a diacritic is uncertain
- Entries translated from one language only (e.g. EN→PL auto-translated to BE without independent verification)

A `needs_review: true` entry is **valid and welcome** in the dataset — it marks work that needs a human pass, not broken data. Never suppress the flag to make data look cleaner.

---

## Language rules

### Polish
- Always use correct diacritics: `ą ć ę ł ń ó ś ź ż`.
- Distinguish `ó` / `u` and `rz` / `ż` — do not simplify.
- Include grammatical gender in `notes` when it affects a learner's choice of form.

### Belarusian (`be` field)
- **Script:** Cyrillic only in the `be` field.
- **Orthography:** Narkamauka (the official post-1933 state standard, also called "academic"). Do not use Taraškievica (the classical 1918 orthography) unless the entry is explicitly tagged `"orthography": "taraskievica"`.
- Key Narkamauka features to remember:
  - аканне is reflected in spelling: `вада` (not `вода`)
  - `дж` / `дз` affricates spelled as digraphs
  - Hard `р` (no soft ры/рі distinction)
- If unsure whether a spelling is Narkamauka-compliant, set `needs_review: true`.

### Belarusian Łacinka (`be_lacinka` field)
- Use the standard Łacinka system (based on the 1962 Kipel/BNR convention, widely used in diaspora publishing).
- The field is **optional** — omit it entirely rather than guess.
- Do not romanise Cyrillic letter-by-letter as a substitute; that is not Łacinka.
- When present, it must correspond exactly to the `be` Cyrillic value.

---

## Categories

Entries must belong to one category (used for trainer filtering and spaced-repetition decks):

| Category key | Description |
|---|---|
| `greetings` | Hellos, goodbyes, polite openers |
| `numbers` | Cardinal and ordinal numbers |
| `time` | Hours, days, months, seasons |
| `family` | Family members and relationships |
| `food` | Food, drink, ordering, restaurant |
| `travel` | Transport, directions, accommodation |
| `shopping` | Stores, prices, transactions |
| `body_health` | Body parts, illness, pharmacy |
| `emotions` | Feelings, reactions |
| `work` | Professions, workplace, office |
| `nature` | Animals, plants, weather, geography |
| `grammar_particles` | Common connectors, particles, filler phrases |
| `misc` | Anything that doesn't fit above (review periodically to refactor) |

---

## Trainer modes (spec)

The trainer reads entries from `data/` and supports these exercise modes:

| Mode | Prompt → Answer |
|---|---|
| `pl_from_en` | English gloss → type/choose Polish |
| `pl_from_be` | Belarusian → type/choose Polish |
| `en_from_pl` | Polish → type/choose English |
| `be_from_pl` | Polish → type/choose Belarusian |
| `lacinka_from_be` | Cyrillic BE → type Łacinka (optional mode, requires `be_lacinka` field) |

Entries with `needs_review: true` are **excluded from trainer quizzes** by default. They can be enabled with an explicit `--include-unreviewed` flag for contributor review sessions.

---

## Directory layout (target)

```
data/
  greetings.json
  numbers.json
  time.json
  ...                     # one file per category
src/
  loader.ts               # parses and validates data/
  trainer.ts              # quiz engine
  schema.ts               # Zod (or similar) schema matching §Data schema
  cli.ts                  # entry point
tests/
  schema.test.ts          # validates every entry in data/ against schema
  trainer.test.ts
docs/
  lacinka.md              # Łacinka reference for contributors
  narkamauka.md           # Narkamauka orthography quick-reference
CLAUDE.md
LICENSE
```

---

## Adding or editing entries

1. Pick the correct category file under `data/`.
2. Assign a unique `id` following the `<category>_<NNN>` pattern (pad to 3 digits).
3. Fill required fields (`pl`, `en`, `be`, `category`).
4. Add `be_lacinka` only if you are confident in the Łacinka form.
5. If **any** field is uncertain, set `"needs_review": true` — do not leave it out.
6. Run `npm test` (or equivalent) to validate schema before committing.

### When Claude adds entries

Claude may propose entries for human review. Any entry Claude generates **must** carry `"needs_review": true` unless the value is a well-known, unambiguous item (e.g. `"be": "адзін"` for the number one) that Claude can cite from a reliable language reference. When in doubt, flag it.

---

## What Claude should never do in this repo

- Emit a Belarusian translation without `needs_review: true` unless the value is verifiably correct.
- Use bare-ASCII substitutes for Polish diacritics in data files.
- Silently store Taraškievica spellings in the `be` field.
- Fabricate `be_lacinka` values by naive romanisation.
- Remove a `needs_review: true` flag without human confirmation that the entry has been verified.

---

## Useful references (for contributors)

- Belarusian orthography rules: *Правілы беларускай арфаграфіі і пунктуацыі* (2008 official edition)
- Łacinka standard: Kipel & Kipel, *Byelorussian-English Dictionary* (1988) appendix; also jiaslonak.org
- Polish IPA guide: Polish Phonology (Wikipedia) or Morciniec & Prędota *Podręczny słownik fonetyczny*
