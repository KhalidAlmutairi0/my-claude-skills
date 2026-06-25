---
name: rfp-deck-review
description: Validate a generated RFP slide deck before shipping — check phase alignment, source attribution, slide count, language consistency, and confidence map. Use after running the generate flow when the user says /rfp-deck-review or asks to "review the deck" / "check the generated slides".
---

# RFP Deck Review

Pre-flight checks for a generated deck before the user sends it to a client.

## When to invoke

User says any of: `/rfp-deck-review`, "review the deck", "check the generated slides", "is the deck ready", "QA the deck".

## Inputs

Ask the user (only what you can't infer):
1. Path to the generated `.pptx` (or the generation run id / output dir).
2. Path to the source RFP and any knowledge-base docs that fed it, if not obvious from the run.
3. Target language (default: match the source RFP language).

## Checklist — run in this order

### 1. Structural
- Slide count matches the phase count from `extract-phases`. If dynamic, confirm it's within the expected range for the RFP size.
- No empty or placeholder slides (`{{phase_title}}`, "TBD", "Lorem ipsum").
- Title slide has client name, project name, date.

### 2. Phase alignment
- Each slide maps to exactly one phase from the user-edited phase list (not the re-extracted one — see commit 1c19aeb).
- Phase order in the deck matches the user's edited order.
- No phases dropped or duplicated.

### 3. Source attribution
- Every claim/number on a slide can be traced to the source RFP or KB doc.
- Flag any slide where the source detector confidence is below threshold.
- Check the slide confidence map (`components/SlideConfidenceMap.tsx` style output) — list any red/yellow slides.

### 4. Language & tone
- All text is in the target language (no English leaking into Arabic deck, etc.).
- Fill functions ran in the right language (see commit ac625ca).
- Consistent terminology across slides (same term for the same concept).

### 5. File integrity
- File opens without warnings in PowerPoint / Keynote.
- Fonts embed correctly.
- Images are not pixelated or stretched.
- File size is reasonable (<25MB unless deck has heavy imagery).

## Output

Reply with:
```
RFP Deck Review — <filename>

PASS: <count> checks
FAIL: <count> checks
WARN: <count> checks

Failures (fix before shipping):
- <slide #>: <what's wrong> → <suggested fix>

Warnings (review with user):
- <slide #>: <what to verify>

Verdict: SHIP / FIX-FIRST / REGENERATE
```

If verdict is REGENERATE, name the root cause (bad phase extraction, wrong source detection, language mismatch) so the user knows which step to re-run.

## Do not

- Do not regenerate the deck yourself — only review and report.
- Do not modify the `.pptx` in place.
- Do not skip the confidence map check even if structure looks fine — past incidents involved structurally-correct decks with fabricated content.
