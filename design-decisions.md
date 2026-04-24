# Medicine Revision System — Design Decisions

Companion document to `index.html`. The HTML contains the working system; this document contains the *why*. If the HTML is the code, this is the architectural journal. Keep it alongside the HTML in your GitHub repo. You don't need to read it day-to-day. Read it (or hand it to Claude) when you want to change the system and don't want to repeat old mistakes.

---

## Load-bearing rules and why they exist

**The 2-job source hierarchy (CONTENT vs EMPHASIS).** Slides give you the teaching points; transcripts give you the examiner's voice. These are different jobs, so they get separate rankings. Collapsing them into one ranking forces a false choice ("do I trust slides or transcripts more?") when the right answer is almost always "slides for facts, transcripts for what matters within those facts." Conflict resolution: slide wins on fact unless the lecturer explicitly overrides ("ignore that on the slide"); transcript wins on emphasis/weight always.

**Notion notes as fallback, not content source.** Student-made notes are the worst possible tiebreaker because they're one student's interpretation of the same conflict you're trying to resolve. They're useful for filling specific gaps (unreadable slide, undefined abbreviation, verbal examples from transcript not on slides) and as a last-pass sanity check. Never as primary content.

**Archetype-first classification (MECHANISM / CASCADE / ATLAS / MIXED).** The reason this exists: different lecture shapes need different teaching templates. Mechanism lectures have one unifying concept and apply outward. Cascade lectures are a chain; you need the skeleton before the words. Atlas lectures are N parallel items with no unifying mechanism; slide-order teaching produces mush. Mixed lectures need a hybrid structure. Without classification, Claude defaults to slide order, which is almost always wrong. The classification happens in Prompt 1 before teaching starts, so the output has a chance to be structured correctly from the first turn.

**"Never teach in slide order by default."** Slide order is lecture-presentation order, not learning order. The two almost always differ. This rule is the most-violated one if Claude isn't reminded, which is why it's duplicated across Part A (project instructions) and Prompt 2 (teach prompt).

**Bundle shape taxonomy (parallel contrast / sequential / hub-and-spoke / shared outcomes / loose link).** Emerged because "multi-lecture upload" is too vague. T1DM+T2DM is a contrast; infertility+reproductive treatments is a sequence; hypertension+RAAS+devices is hub-and-spoke; T1+T2+complications is shared outcomes. Each shape needs different teaching order and different overview-page content. A single "bundle" template would collapse these differences and produce a worse output for all of them.

**Atomic pages, not megapages, in bundle outputs.** One Notion page per lecture, plus an overview page. Reasoning: atomic pages survive six weeks later when you want to revise just T2DM — you shouldn't have to scroll through T1DM first. Atomic pages also compose — you can add a fifth linked lecture later by running the single-lecture workflow and adding cross-references, rather than rebuilding from scratch. Cross-linking happens through explicit 🟦 callouts pointing at other pages, not through merging.

**Open every section with the single unifying intuition.** The move that separates "structurally correct teaching" from "teaching that clicks." The calcium example (Ca²⁺ stabilises Na⁺ channels → hypo/hyper are mirror images of one excitability axis) is the known-good reference. Without this rule, Claude produces outputs that have all the right sections and cover all the right material but don't leave you with a single mental model you can apply. With it, subsequent details "snap into place" instead of being memorised.

**Rank [DE-EMPHASISED] items, don't isolate them.** Calcitonin example: it should sit in the calcium-hormones table with a "clinical weight" column marking it Minor, not in its own section headed "ignore this." Isolating a minor player paradoxically gives it more visual weight than it deserves and tells you the conclusion without showing the comparison that earned it. Followed by a high-yield callout converting the de-emphasis into a recognisable exam pattern ("thyroidectomy MCQ → parathyroid damage, not calcitonin loss").

**Checkpoint-by-default, not archetype-conditional.** Checkpoints between sections protect quality on long outputs — late sections degrade when an output runs very long. Earlier I tried making checkpoints conditional on archetype (ATLAS/MIXED pause, MECHANISM/CASCADE don't) and it made teaching noticeably worse because Claude took the "deliver everything at once" branch whenever it was available, and quality dropped. Reverted to blunt rule plus user-triggered override ("no checkpoints"). The override handles the minority case; the default handles the majority case.

**Lecture material fidelity over neatness.** If the slide has a number or qualifier, state it. If the slide doesn't, don't invent one. Don't merge separate points into a vague summary if that loses examinable detail. Applies identically to `.pptx`, `.pdf`, PDF-export-of-slides, and slide images. PDF-specific gotcha: if a page's text is rendered as an image and doesn't OCR, Claude has to stop and ask for a re-upload rather than guess.

**Figure pipeline parameters (200 DPI / q90 / 1400px / fractional crop coords).** 200 DPI: keeps small figure labels legible when Claude views each slide for triage. Less and the labels get fuzzy, triage accuracy drops, crop coordinates become imprecise. q90: essentially lossless for slide content, handles text-heavy figures without visible compression artifacts. Less and text-heavy figures show mosquito noise. 1400px max width: gives complex pathway/histology labels room to stay crisp when zoomed. Less and the images are fine on phone screens but soft on laptops. Fractional crop coordinates (not absolute pixels): survive re-rendering at any resolution. File size for a whole lecture: ~3–5MB, trivial.

**Filename convention `L[lecture]_[figure]_[slug].jpg`.** Designed specifically so Cowork can match JPEGs to `📎 Figure LX.Y` references in the Notion page via prefix. Without this convention, image embedding would require semantic matching, which is fragile.

**Keep `📎 Figure` references visible even after images are embedded.** Two routes to every figure: the `📎` caption reference (visible when scrolling without opening toggles) and the image itself (visible inside the toggle). Plus the companion PDF as fallback if Cowork misses an upload. Three independent paths, which means no single failure mode breaks figure access.

---

## Rejected approaches (don't reinvent these)

**Megapage instead of atomic pages for bundles.** Rejected because you want to land on "T2DM" six weeks later and see that lecture, not scroll past T1DM. Also non-composable — adding a fifth linked lecture requires rebuilding the megapage. Atomic pages + cross-references is the right shape.

**Embedding images via Markdown syntax in Prompt 3 output.** Rejected because Markdown image syntax requires a URL or filesystem path, and Cowork resolving local paths during upload is more fragile than the filename-prefix match approach. Silent failures on path mismatch.

**Screenshot worklist instead of auto-crop.** Was briefly the design when I wrongly assumed Claude couldn't process/save images locally. Corrected: Claude can rasterize slides, view them, crop via PIL, and compile a PDF. The worklist approach was abandoned as soon as this was clarified.

**Sticky bottom bar holding Prompts 2–4 (Option C).** Built as an alternative to duplicating prompts across Single/Retrofit tabs. Rejected because the persistent dark strip at the bottom of the viewport nags at peripheral attention when reading reference material (Parts A/B/Notes). Option A (duplicate inline across tabs) was cleaner — each tab becomes a complete workflow, no tab-flipping mid-task.

**Single linear layout without tabs.** Tried briefly. The page became a scroll marathon because Single + Retrofit + Bundle prompts all sat in sequence. Tabs + jump-nav + collapsed explainers is the current answer.

**Archetype-conditional checkpointing.** Detailed above. Looked smart; produced worse output. Don't re-add.

**SBA-distractor rule for [DE-EMPHASISED] items.** I inferred from a calcitonin-as-SBA-distractor example that the rule should be "weave de-emphasised items into SBAs." Wrong inference — the user's actual preferred treatment was the comparison-table-with-clinical-weight-column, not the SBA. Removed and replaced with the correct rule. Lesson: don't generalise from an uploaded example without checking which specific part of it the user liked.

---

## Known-good examples (reference points)

**Unifying intuition: calcium homeostasis.** "Extracellular Ca²⁺ stabilises voltage-gated Na⁺ channels. High Ca = hard to depolarise = sluggish. Low Ca = easy to depolarise = hyperexcitable. Hypo- and hyper-calcaemia symptoms are mirror images of one excitability axis." Followed by a 3-column comparison table. The line "once you own this one idea, you don't need to memorise symptom lists — you can derive them" is the shape of a good intuition opener.

**Unifying intuition: vitamin D cascade.** "Three organs, two enzymes, one active product." Compression of the whole pathway into a headline that can be said in one breath, stated before the diagram appears.

**Ranked de-emphasis: calcium regulators table.** Calcitriol / PTH / Calcitonin in one table, with a "Clinical weight" column showing Major / Major / Minor, followed by a yellow callout: "if an MCQ tells you someone has had their thyroid out and asks about calcium, the answer is about parathyroid damage, not loss of calcitonin." Example of turning de-emphasis into a recognisable exam pattern instead of a dismissal.

**Atlas card template (from GI cancers thinking).** For each organ/entity: epidemiology/risk → presentation → investigations (with reasoning for each) → staging essentials → treatment ladder (curative → palliative) → prognosis → one exam trap. Same template for every entity, so the brain can compare across columns.

**Interleaved SBA block.** 10–15 questions mixed across all entities in an atlas at the end of teaching. Forces discrimination ("does this stem fit X or Y?") rather than blocked practice ("all colon Qs, then all pancreas Qs"). Blocked feels fluent and doesn't transfer; interleaved feels harder and transfers.

---

## User preferences calibrated over iterations

- Prefers intuition-first teaching. Not "here's the structure, now fill it in" but "here's the single idea; from this you can derive everything else."
- Dislikes big tables. Max 4×4. Split bigger ones into multiple small ones or decision trees in code blocks.
- Prefers comparison-with-ranking over isolation for minor/de-emphasised content.
- Wants checkpoints ON by default. Quality > speed.
- Not opinionated about SBA distractor construction specifically.
- Happy with q90 JPEGs even though they're "too clear" — storage is cheap, clarity on zoom matters.
- Wants 📎 references kept even after images embed — two routes to the figure is better than one.
- Prefers atomic Notion pages over megapages, always.
- Uses GitHub Pages (index.html deployment) to view on iOS because Safari won't open local HTML. Workflow: edit → commit → view on phone.
- Tab structure with jump-nav and collapsed explainers is the current UI preference. Option A (duplication across tabs, each self-contained) beats Option C (sticky bar). Tried both; Option A won.

---

## What's stored where

- **`index.html`** — the working system (Parts A, B, all 5 prompts × 3 workflows, Field Notes, UI)
- **`medicine-revision-system.md`** — the same system in plain markdown (for editing, diffing, version history)
- **This file** (`design-decisions.md`) — the why, the rejected alternatives, the calibration history
- **`briefing.md`** — one-page on-demand briefing to paste into a fresh Claude chat if you want help tweaking the system

---

## Calibration warnings for future edits

1. **Don't re-optimise checkpoints into conditionals.** Blunt default + explicit opt-out is correct.
2. **Don't add rules without concrete examples.** Principle-only rules ("teach intuitively") don't bind; rules with examples ("before hypocalcaemia symptoms, state that Ca²⁺ stabilises Na⁺ channels so the symptom lists become mirror images") do.
3. **When inferring rules from user-preferred output, confirm which specific part they liked.** Don't generalise from a nearby feature (SBA distractor ≠ comparison table, even though both mention the same content).
4. **Shape rules > content rules.** "Open with the unifying intuition" works on any subject. "Teach X before Y" only works for one lecture. Always prefer shape.
5. **Concrete numbers (200 DPI, q90, 1400px, 3–5 chunks per toggle, max 4×4 tables) beat vague guidance.** Vague guidance drifts across runs; numbers don't.
6. **Test a change on one lecture before committing.** The checkpoint over-optimisation would have been caught in one atlas lecture if I'd run it.
