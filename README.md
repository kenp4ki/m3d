# Medicine Revision System

A reproducible pipeline for turning uploaded lecture files into a deeply-understood, Notion-ready revision page — with archetype-aware teaching, embedded figures, and exam-grade recall.

---

## What's in this repo

| File | What it is | When you use it |
|---|---|---|
| **`index.html`** | The working system. Parts A & B (project instructions), all 5 prompts × 3 workflow variants, field notes, UI. Opens in any browser. | Daily. This is what you view on your phone to grab prompts. |
| **`medicine-revision-system.md`** | Same content as `index.html` but in plain markdown. | When you want to edit or version-control changes without HTML escaping. |
| **`design-decisions.md`** | The *why* behind the system. Load-bearing rules, rejected approaches, calibration history, user preferences, warnings for future edits. | When tuning the system — or when handing it to a new Claude instance that needs to understand design intent. |
| **`briefing.md`** | One-page intro to paste into a fresh Claude chat so a new instance can help without you re-explaining context. | When starting a new chat to tweak the system, switching models, or hitting length limits. |

---

## How to use the system

**Setup (once per module):** open `index.html`, copy Part A and Part B back-to-back, paste into the *Project instructions* field of a Claude Project.

**Per lecture:** upload your files into a new chat inside that Project. Open the right tab in `index.html` (Single lecture / Retrofit old chat / Multi-lecture bundle). Send Prompts 1 → 2 → 3 → 4 → 5 in sequence. Copy each prompt with the Copy button, paste into Claude, wait for output, move to the next.

**What each prompt does:**
- **P1** — Audit every slide (rasterized at 200 DPI for visual fidelity), catalogue figures with crop coordinates, classify the lecture archetype
- **P2** — Teach using the archetype-appropriate template (mechanism / cascade / atlas / mixed)
- **P3** — Build the Notion-ready `.md` + crop figures into a companion PDF
- **P4** — Render the `.md` into a Notion page (via Claude Cowork)
- **P5** — Embed each figure into the Notion page below its 📎 reference (via Cowork)

---

## If you're new to the repo

1. Open `index.html` in a browser. That's the whole working system.
2. Read `design-decisions.md` if you want to understand *why* rules are the way they are before modifying anything.
3. If you're a different Claude instance, read `briefing.md` first — it's written for you.

---

## File conventions

- Cropped figure JPEGs produced by Prompt 3 follow the pattern `L[lecture]_[figure]_[slug].jpg` (e.g. `L3_2_substantia_nigra.jpg`). This lets Prompt 5 match files to 📎 references in the Notion page by prefix.
- Callout colours in the generated Notion pages: 🟥 trap / 🟨 high-yield / 🟦 key distinction.
- All figure references use the format `📎 Figure L[lecture#].[figure#] — [caption]`.
- Atomic pages always: one Notion page per lecture, never megapages.

---

## Version history

This repo is the accumulated iteration of a revision workflow. See `design-decisions.md` for the full record of what changed, what was rejected, and why.
