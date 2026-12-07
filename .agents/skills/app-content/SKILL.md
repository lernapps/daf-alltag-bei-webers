---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

## Curriculum

- **Subject & level:** German as a Foreign Language (`subject: daf`), CEFR **A1–B1** (learning map bands `5-6` for A1 Chapters 1–2, `7-8` for A2 Chapter 3, `9-10` for B1 Chapter 4).
- **Orientation:** Learning map `https://lernapps.net/apps/map/daf.json` (canonical source `lernapps/apps/map/daf.yaml`, based on ZfA/KMK *Rahmenplan DaF*, Goethe-Institut / ÖSD / telc A1–B1, and CEFR Companion Volume 2020) and build brief `lernapps/apps#881` (part of overview epic `lernapps/apps#887`).
- **Standard variety:** Standard German as used in Germany (*Bundesdeutsch*) only — Austrian and Swiss everyday specialties are excluded at A1.
- **Languages:** `languages: [de, en]` (`de` first per `@lernapps/app-templates 0.20.0`, full English UI tree at `/en/`).

## Competencies

### Chapter 1: `familie-alltag` — Family, Home, Routine and Meals (A1 · 5–6)
- Recap page: `src/familie-alltag/vorwissen.yaml`
1. `familie-freunde` → `src/familie-alltag/familie-freunde.yaml`
2. `wohnen-zimmer` → `src/familie-alltag/wohnen-zimmer.yaml`
3. `tagesablauf-freizeit` → `src/familie-alltag/tagesablauf-freizeit.yaml`
4. `essen-trinken-einkaufen` → `src/familie-alltag/essen-trinken-einkaufen.yaml`
5. `esskultur-mahlzeiten` → `src/familie-alltag/esskultur-mahlzeiten.yaml`

### Chapter 2: `koerper-wetter-alltag` — Body, Weather, Holidays and Everyday Dialogues (A1 · 5–6)
- Recap page: `src/koerper-wetter-alltag/vorwissen.yaml`
6. `koerper-gesundheit-a1` → `src/koerper-wetter-alltag/koerper-gesundheit-a1.yaml`
7. `wetter-jahreszeiten` → `src/koerper-wetter-alltag/wetter-jahreszeiten.yaml`
8. `feiertage-braeuche-a1` → `src/koerper-wetter-alltag/feiertage-braeuche-a1.yaml`
9. `alltagsgespraeche-a1` → `src/koerper-wetter-alltag/alltagsgespraeche-a1.yaml`

### Chapter 3: `kleidung-gesundheit-nachbarschaft` — Clothes, Doctor Visits, Neighborhood and Emails (A2 · 7–8)
- Recap page: `src/kleidung-gesundheit-nachbarschaft/vorwissen.yaml`
10. `kleidung-aussehen` → `src/kleidung-gesundheit-nachbarschaft/kleidung-aussehen.yaml`
11. `gesundheit-arztbesuch` → `src/kleidung-gesundheit-nachbarschaft/gesundheit-arztbesuch.yaml`
12. `wohnen-nachbarschaft` → `src/kleidung-gesundheit-nachbarschaft/wohnen-nachbarschaft.yaml`
13. `emails-briefe-privat` → `src/kleidung-gesundheit-nachbarschaft/emails-briefe-privat.yaml`

### Chapter 4: `ernaehrung-fitness` — Nutrition, Fitness and Well-Being (B1 · 9–10)
14. `gesundheit-ernaehrung-b1` → `src/ernaehrung-fitness/gesundheit-ernaehrung-b1.yaml`

## Content structure

- **Story world (fixed across all pages):** **Peter** (12 at A1, *Klasse 6*, growing naturally to 13–14 at A2 and 15 at B1) moves with his parents for a year to **Lindenberg**, a fictional mid-sized town in central Germany. Close family friends **Familie Weber** (**Frau Weber / Katrin**, **Herr Weber / Thomas**, **Lukas** 12 at A1, **Mina** 9 at A1), classmate **Nadia** (12 at A1), and class teacher **Herr Braun** appear throughout. Recurring artifact: **Peter's Lindenberg Notebook** (*Peters Lindenberg-Heft*).
- **Page flow (1 competency per page):**
  1. Contextual Lindenberg scene + custom inline SVG figure and/or `vocabulary` / `table` / `example` block + concise `note` naming the main English-speaker trap.
  2. `uebung` (Practice): **4 varied exercises** per competency page (≤ 2 guessable choices, ≥ 2 active tasks: `matching`, `ordering`, `number`, `language-task` gap/choice/write).
- **Chapter self-assessment:** Every `chapter.yaml` defines `selfAssessment` drawing self-contained exercises from its competency pages (16 exercises total across all 4 chapters).

## Terminology

- **Address to learners:** Informal *you* in English (`en`) and informal *du* in German (`de`) throughout.
- **Standard German in Germany (*Bundesdeutsch*):** *Brötchen*, *Pfand*, *Abendbrot*, *Fahrrad*, *Hausordnung*, *Stoßlüften*, *Mülltrennung*, *Versichertenkarte*, *Krankschreibung*, *Krankenkasse*, decimal comma in Euro prices (`4,50 €`).
- **Avoided:** "host family / Gastfamilie", "exchange year / Austauschjahr", Austrian/Swiss everyday specialties at A1, adult tipping/bureaucracy scenes for 12-year-olds.

## Exercise patterns

- **Pattern 1 — Vocabulary & category matching (`matching`):** Match German nouns (with articles), waste bins, holidays, or phrases to meanings/roles (e.g., `koerperteile-zuordnen`, `muelltrennung-zuordnen`).
- **Pattern 2 — Guided completion (`language-task`, `mode: gap` or `choice`):** `languages: { source: en, target: de }`, plain English `source`, German `[gap]` targets, `form: { case: hint, punctuation: ok }` (e.g., `schmerzen-sagen`, `wetter-saetze`, `b1-gesundheit-luecken`).
- **Pattern 3 — Sequence & dialogue ordering (`ordering`):** Order seasons, holidays, shop dialogues, doctor visits, or email structure (e.g., `dialog-reihenfolge`, `arztbesuch-ablauf`, `email-aufbau-ordnen`).
- **Pattern 4 — Everyday judgment & facts (`single-choice`, `multiple-choice`, `true-false`, `number`):** Check real German everyday norms, Pfand math, quiet hours, dosage labels, and B1 advice (e.g., `pfand-rechnen`, `ruhezeiten-regeln`, `b1-ratschlag-waehlen`).

## Figures

- **Peter's Lindenberg Notebook SVGs (`src/images/*.svg`, 9 total):** `weber-family-tree.svg`, `lindenberg-floor-plan.svg`, `daily-routine-timeline.svg`, `meals-bakery-card.svg`, `body-ache-pattern.svg`, `weather-seasons-card.svg`, `wardrobe-size-tag.svg`, `recycling-bins-card.svg`, `health-balance-card.svg`.
- **Conventions:** Self-drawn inline SVGs, `viewBox="0 0 340 <h>"` (clean at 360 px), ≥ 4.5:1 contrast in light and dark mode, ≥ 24 px clear space at bottom-right for the runtime `© CC0-1.0` badge, `source: { de: "Eigene Zeichnung", en: "Own drawing" }`, `licence: CC0-1.0`, zero answer leaks.

## Sources

- `https://lernapps.net/apps/map/daf.json` (canonical `lernapps/apps/map/daf.yaml`) — verified.
- `lernapps/apps#887` (DaF explainer overview) and `lernapps/apps#881` (build brief) — verified.
- Basic vocabulary `map/daf/vocabulary/` — not yet published; vocabulary follows CEFR A1–B1 lists and is introduced in `vocabulary` blocks on each page.

## Adding a chapter or round

1. Check `https://lernapps.net/apps/map/daf.json` for competency ids and `requires`.
2. Create `src/<chapter-id>/chapter.yaml` (with `selfAssessment`) and one YAML file per competency (plus a compact `vorwissen.yaml` recap page if external prerequisites apply).
3. Register `<chapter-id>` in `src/app.yaml` (`chapters`).
4. Follow the 4-exercise pattern and 340 px SVG conventions above, and update this content guide.
5. Run `npx vp check --fix`, `npx vp build`, and `npx --no -- lernapps check`, then commit and push on `work`.

## Rules learned from mistakes

- Protagonist is **Peter** (never "Sam"); at A1 he is **12 (*Klasse 6*)** moving with his parents, and Familie Weber (Lukas 12, Mina 9) are family friends — never a host family or exchange year.
- Keep A1 scenes authentic for 12-year-olds (ice-cream shop, bakery, pocket money, cycling to school — never a 12-year-old paying adult café bills + tips).
- In `language-task`, `cue`, `source`, `target`, and `distractors` are plain strings, while `vocabulary` `note` and `number` `unit` are `{ de, en }` maps.
- Leave ≥ 24 px clear space at the bottom-right of every `src/images/*.svg` so the `© CC0-1.0` badge never overlaps text at 360 px.
