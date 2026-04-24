# Briefing for a new Claude instance

Paste this into a fresh chat if you want help tweaking the medicine revision system. It tells the new Claude what the system is, what files exist, and what the key conventions are — without you having to re-explain the architecture.

---

```
I'm working on a medicine revision system I built with an earlier Claude instance. Here's what you need to know.

WHAT THE SYSTEM DOES
Turns uploaded lecture files (.pptx/.pdf slides, lecture PDFs, tutorials, TBLs, transcripts, student Notion notes) into a Notion-ready revision page with embedded figures, plus a companion PDF. Three workflow variants: single-lecture, retrofit-for-old-chats, and multi-lecture bundle (2–3 linked lectures).

PIPELINE (per lecture)
- Prompt 1: Audit + figure inventory + archetype classification. Claude rasterizes every slide to JPEG at 200 DPI, views them, tags teaching points with transcript-emphasis markers ([EXAMINER SIGNAL] / [REPEATED] / [DE-EMPHASISED] / [TUTORIAL/TBL REINFORCED] / [CONFLICT]), and classifies the lecture as MECHANISM / CASCADE / ATLAS / MIXED.
- Prompt 2: Teach. Archetype-appropriate template. Checkpoints between sections by default (override with "no checkpoints").
- Prompt 3: Build a Notion-ready .md + crop figures via PIL (q90, max 1400px) + compile into a companion PDF.
- Prompt 4: Cowork renders the .md as a Notion page.
- Prompt 5: Cowork embeds the JPEGs into the Notion page, matching by filename prefix (L3_2_*.jpg slots under 📎 Figure L3.2). The 📎 reference stays visible as a caption above the image.

KEY CONVENTIONS
- Three callout colours in Notion: 🟥 traps, 🟨 high-yield/lecturer-emphasised, 🟦 key distinctions/reusable patterns.
- Toggle blocks are ### headings starting with "Q:".
- Figures referenced as "📎 Figure L[lecture#].[figure#] — [caption]".
- Filename format for cropped JPEGs: L[lecture]_[figure]_[slug].jpg.
- Bundle outputs are atomic (one .md per lecture + one overview .md), never megapages.

LOAD-BEARING RULES I CARE ABOUT
- Every teaching section opens with the single unifying intuition that makes the rest derivable (not a summary, not a list). Example: "Ca²⁺ stabilises Na⁺ channels → hypo-Ca is hyperexcitable / hyper-Ca is sluggish / symptoms are mirror images of one axis."
- [DE-EMPHASISED] items are ranked alongside major players in the same comparison structure (e.g. calcitonin in the calcium-hormones table with a "Clinical weight: Minor" column), not isolated in their own dismissive section.
- Never teach in slide order. Always reorganise into archetype-appropriate order.
- Atlas lectures get: territory map → identical-template cards per item → cross-cutting patterns → interleaved SBA block forcing discrimination.
- Cascade lectures get: pathway skeleton first (code block or diagram) → meaning layered onto each step → clinical applications.
- Mechanism lectures get: unifying concept first → causal/logical order → applications.
- Lecture transcripts are the examiner's voice — transcript emphasis outranks slide emphasis for what matters (but slides win on facts).
- Student Notion notes are fallback only, never primary content.

MY PREFERENCES
- Intuition-first over structure-first. I want to feel like I could derive unseen details from what I learned.
- Max 4×4 tables. Split bigger ones.
- Keep 📎 references even when images embed — two routes to every figure.
- Checkpoints ON by default. Quality > speed.
- q90 / 1400px for figures is deliberate — clarity on zoom matters more than file size.
- Atomic Notion pages, always.
- I'm on iOS; I view the system via GitHub Pages (index.html in a repo).

FILES IN THE REPO
- index.html: the working system (all prompts, field notes, UI)
- medicine-revision-system.md: the same content in plain markdown for editing
- design-decisions.md: the reasoning, rejected alternatives, calibration history
- briefing.md: this file

WHAT I MIGHT ASK FOR
- Tune a specific prompt based on observed output.
- Add/remove a rule based on a lecture experiment.
- Add a new workflow variant (e.g. TBL-specific, past-paper-integration).
- Adjust the UI.
- Diagnose why a specific lecture output fell short.

BEFORE SUGGESTING CHANGES
- Read design-decisions.md for the "why" behind existing rules.
- Don't re-optimise things marked as rejected (archetype-conditional checkpointing, megapages, sticky bottom bar, Markdown image embedding).
- Don't generalise from user-preferred examples without confirming which specific feature was the preferred one — I once said I liked an output and the earlier Claude inferred the wrong rule from it.
- Shape rules (how content is arranged) are stronger than content rules (what content to include). Prefer shape.
- Concrete numbers beat vague guidance.

I'll share the current index.html or the relevant excerpt when I ask for help. Ready to hear what I need.
```

---

## When to use this briefing

- Starting a new chat to tweak the system without re-explaining context
- Switching Claude models (e.g. Opus → Sonnet) mid-project
- Chat hitting length limits and needing to migrate
- Sharing the system with another user who wants to adapt it

## What to attach alongside the briefing

- `index.html` (or the relevant section) if asking for a specific tweak
- `design-decisions.md` if asking for anything structural

The briefing is deliberately brief. If the new Claude needs more context on a rejected option or a design trade-off, they can ask — `design-decisions.md` has the answers.
