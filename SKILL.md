---
name: confirmed-ux
description: Use when the user says they're about to ship a finished Figma design to Codex (e.g. "I'm about to ship to Codex"). Locks the final Figma UX into 1-to-1 handoff notes, exact motion specs and Figma Dev Mode annotations so Codex can rebuild it with no guessing.
---

# Confirmed UX: hand off to Codex 1-to-1

The Figma design is final. Make sure Codex can rebuild it exactly, with no guessing.

## 1. Read the source of truth
- The Figma file the user names (`<FIGMA_FILE_URL>`). Read its foundations or tokens page, every screen page and any landing or marketing frames. If the user didn't name a file, ask for the link before starting.
- The repo's handoff docs: `<NOTES_FILE>` (for example `DESIGN_NOTES.md`), `AGENTS.md`, and any older design handoff docs.
- Figma wins over the older docs. If they disagree, update the docs and list what changed.

## 2. Audit every screen and component
For each screen, record:
- its Figma node ID and screen name
- the exact copy, word for word
- the color tokens, and which are core palette versus accent-only
- the type styles and any custom sizes, with their exact numbers
- spacing, radius and auto-layout direction
- every state: default, hover, pressed, disabled, empty, loading, error
- the links and where each one goes

## 3. Specify motion exactly
For every animation, record:
- what triggers it
- its duration in ms and its delay
- the easing, as a cubic-bezier curve or spring values
- the properties that animate, with start and end values
- the order of a sequence
- whether it loops, and how many times

Don't skip small ones: loaders, count-ups, marquees, accordions, success and transition states all count.

## 4. Annotate in Figma
- Add a Dev Mode annotation to each section saying how it behaves and how it animates.
- Name every layer meaningfully, with no default "Frame 12" or "Rectangle 4" layers left.
- Bind every fill, stroke and text color to a local variable or token.

## 5. Update the handoff docs
- `<NOTES_FILE>`: the user journey tree, then per-screen specs, then motion specs, then product rules, then open questions.
- `AGENTS.md`: tell Codex to read `<NOTES_FILE>` first, follow it 1-to-1, and ask rather than invent.
- Keep any existing product rules (pricing, trials, limits, policies) unless the user changes them.

## 6. Report back
Return a short summary: what changed, links to the updated docs, and any gaps only the user can decide. Don't ship while a gap is open.
