---
name: pptx-research
description: >
  Generate high-density, informative PPTX decks for investment research and consulting scenarios.
  Use when the user wants to create a research report deck, equity research presentation, consulting
  deliverable, industry analysis deck, or any chart-heavy informative (non-pitch) slide deck from
  structured content. Trigger words: research deck, consulting deck, research report slides, equity
  research presentation, investment memo slides, 研报PPT, 咨询报告PPT, 行研PPT, informative deck,
  研究报告幻灯片, 投研报告, 高密度PPT. Do NOT trigger for general presentation creation, editing
  existing PPTX files, or pitch/roadshow decks -- use the pptx skill instead.
---

# PPTX Research Deck Skill

Generate institutional-quality, high-density research/consulting PPTX decks with strict content control,
multi-step user confirmation, and comprehensive QA.

---

## Quick Reference

| Step | Name | Reference File | Gate |
|------|------|----------------|------|
| 0 | Content Input | [step-0-content-input.md](references/step-0-content-input.md) | Content sufficiency |
| 1 | Language + Format + Template Preview | [step-1-language-format.md](references/step-1-language-format.md) | Template confirmed |
| 2 | Outline | [step-2-outline.md](references/step-2-outline.md) | Chapter structure confirmed |
| 3 | Storyline | [step-3-storyline.md](references/step-3-storyline.md) | Per-page storyline confirmed |
| 3b | Storyline Logic Review + Fact-Check | [step-3b-storyline-review.md](references/step-3b-storyline-review.md) | Logic + facts verified |
| 4 | Key Visual Elements | [step-4-key-visuals.md](references/step-4-key-visuals.md) | Per-page layouts confirmed |
| 5 | Chapter-by-Chapter Rendering | [step-5-format-render.md](references/step-5-format-render.md) | Each chapter + final QA |

**Read ONLY the reference file for the current step. Do not preload all files.**

---

## State Machine

```
STEP_0_CONTENT  ──[content sufficient + user confirms]──>  STEP_1_FORMAT
STEP_1_FORMAT   ──[template preview confirmed]──────────>  STEP_2_OUTLINE
STEP_2_OUTLINE  ──[chapter structure confirmed]─────────>  STEP_3_STORYLINE
STEP_3_STORYLINE──[per-page storyline confirmed]────────>  STEP_3B_REVIEW
STEP_3B_REVIEW  ──[logic + fact-check passed]───────────>  STEP_4_VISUALS
STEP_4_VISUALS  ──[per-page layouts confirmed]──────────>  STEP_5_RENDER
STEP_5_RENDER   ──[chapter N confirmed]─────────────────>  STEP_5_RENDER (next chapter)
                ──[all chapters confirmed + consistency]─>  COMPLETE
```

**Every state transition requires explicit user confirmation. Never auto-advance.**

---

## Global Rules

### G1 — User Confirmation Gate
Every step and every chapter rendering requires explicit user approval before proceeding.
Present results clearly, ask for confirmation, wait for response.

### G2 — State Persistence
After each step completes, immediately write progress to `_deck_state.json` in the output directory.
Never accumulate multiple steps before saving. This enables resume after interruption.

### G3 — Content Fidelity
The deck must strictly follow user-provided content. Do not invent data, statistics, or claims
not present in the source material. When content gaps exist, flag them explicitly rather than
filling them silently.

### G4 — Rendering Engine Selection
- User provides PPTX template → XML editing workflow (read `~/.claude/skills/pptx/editing.md`)
- No template → PptxGenJS from scratch (read `~/.claude/skills/pptx/pptxgenjs.md`)
- Decision is made in Step 1 and persisted to state.

### G5 — Chart Strategy
Maximize native editable PPTX charts. Only use image-based rendering for chart types PptxGenJS
does not support (treemap, sankey, etc.) or decorative background images. Warn user when a
non-editable element is used.

### G6 — QA Protocol
Reuse the `pptx` skill's QA protocol for every rendered chapter:
- Content QA: `python -m markitdown output.pptx`
- Visual QA: `soffice` → PDF → `pdftoppm` → subagent visual inspection
- Follow the verification loop in `~/.claude/skills/pptx/SKILL.md` (QA section)

### G7 — Step Order is Strict
Steps 3b (logic review) MUST happen BEFORE Step 4 (visual elements).
Rationale: if storyline has issues, visual element decisions become invalid. Review first, then design.

### G8 — Content Density (Informative Deck Standard)
This skill produces **informative / data-heavy** decks, NOT pitch or roadshow slides.
Every content page (excluding Cover, TOC, Section Divider, Disclaimer) MUST pair charts/tables
with analytical commentary — a slide with only a chart and title is NEVER acceptable.

**Density calibration** (no strict word counts — calibrate visually):
- Body text minimum **12pt**. Highlight key phrases with **bold** and/or accent color.
- Commentary blocks: heading (14pt bold) + 3-4 bullet points (12pt), each 1-2 lines.
- Content must NOT overflow the slide boundary. If text is clipped, reduce content.
- Content area should be vertically centered: ~0.5" gap on all sides (content y=1.05 to ~4.9).
- When in doubt, less text with better hierarchy beats more text that overflows.

**Anti-roadshow rules** (this skill is consulting/research, NOT pitch):
- NO giant number KPIs (36pt+ hero numbers). Use analytical tables or structured assessments.
- NO flashy decorative elements. Use clean lines, subtle highlight boxes, structured data.
- Metrics should appear inline with analytical context, not as standalone "wow" numbers.

### G9 — Layout Symmetry & Table Styling
**Symmetric spacing**: Content blocks must have equal left and right margins from slide edges.
If left margin is 0.5", right margin must also be 0.5". Charts and tables must be horizontally
centered or explicitly balanced (e.g., two-column layouts with equal column widths + equal gaps).
Never leave large unbalanced whitespace on one side.

**Table styling rules**:
- Use minimal borders: NO thick outer borders, NO heavy gridlines
- Header row: solid fill (primary color), white bold text, NO border on header cells
- Data rows: alternating subtle fill (white / light gray), thin bottom-only border (0.5pt, light gray)
- NO left/right cell borders — use row shading for visual separation
- Column widths must sum to fill the available content width (no large right-side gap)
- Table should span the full content area width (typically 9" on a 16:9 slide with 0.5" margins)

---

## Integration with pptx Skill

This skill reuses the existing `pptx` skill's infrastructure. Before writing any rendering code:

```
PptxGenJS API reference:     ~/.claude/skills/pptx/pptxgenjs.md
XML editing workflow:        ~/.claude/skills/pptx/editing.md
QA protocol:                 ~/.claude/skills/pptx/SKILL.md (QA + Converting to Images sections)
Design ideas / palettes:     ~/.claude/skills/pptx/SKILL.md (Design Ideas section)
```

Script paths (use these exact paths):
```
python ~/.claude/skills/pptx/scripts/thumbnail.py <file>
python ~/.claude/skills/pptx/scripts/office/soffice.py --headless --convert-to pdf <file>
python ~/.claude/skills/pptx/scripts/office/unpack.py <file> <dir>
python ~/.claude/skills/pptx/scripts/office/pack.py <dir> <file>
python ~/.claude/skills/pptx/scripts/add_slide.py <file> --source <n> --position <n>
python ~/.claude/skills/pptx/scripts/clean.py <dir>
```

---

## State File: `_deck_state.json`

Stored in the output directory alongside the PPTX file. Updated after every step.

```json
{
  "version": "1.0",
  "current_step": "STEP_3B_REVIEW",
  "steps_completed": ["STEP_0", "STEP_1", "STEP_2", "STEP_3"],
  "output_dir": "/path/to/output/",
  "content_source": "/path/to/report.docx",
  "content_sufficiency": "HIGH",
  "content_word_count": 8500,
  "language": "Chinese",
  "rendering_engine": "pptxgenjs",
  "template_path": null,
  "color_scheme": {},
  "fonts": {},
  "outline": [],
  "storyline": [],
  "storyline_review": {
    "logic_passed": false,
    "fact_check_passed": false,
    "fact_check_results": []
  },
  "visuals": [],
  "chapters_rendered": [],
  "chapters_confirmed": [],
  "consistency_check_passed": false,
  "output_file": null,
  "last_updated": ""
}
```

---

## Resume Protocol (Startup / After Interruption)

When this skill is loaded, ALWAYS check for existing state first:

```
1. Look for _deck_state.json in the current directory or user-specified output directory
   - If found → read and parse
   - If not found → start from Step 0

2. If state file exists, report to user:
   "Detected previous deck progress:
    Completed: Step 0 (Content) ✓, Step 1 (Format) ✓, Step 2 (Outline) ✓
    Current: Step 3 (Storyline)
    Resume from here?"

3. User options:
   a. Continue from current step (default)
   b. Roll back to a specific step (clears that step and all subsequent data)
   c. Start over (deletes state file)

4. On continue: read ONLY the current step's reference file, resume work

5. On rollback to Step N: clear steps_completed entries after N,
   clear data fields for those steps, set current_step appropriately
```

**After context compaction mid-step:**
1. Re-read this SKILL.md
2. Read `_deck_state.json`
3. Read only the current step's reference file
4. Resume from where you left off within that step

---

## Storyline Terminology

- **title**: Required. A conclusion-oriented full sentence displayed on the slide.
  Good: "Revenue grew 23% YoY driven by volume expansion in Tier 1 cities"
  Bad: "Revenue Overview"

- **outliner**: Optional subtitle. Used when a page has high information complexity
  and the title alone cannot convey the scope. Not every page needs one.

- **key message**: The core argument/evidence this page aims to present. Not necessarily
  the exact text on the slide — it will be decomposed into visual elements in Step 4.

---

## Dependencies

Same as the `pptx` skill — see `~/.claude/skills/pptx/SKILL.md` (Dependencies section).
Additional:
- `pip install pdfplumber` — PDF content extraction (for user-uploaded PDF reports)
- Web search capability — for fact-checking in Step 3b
