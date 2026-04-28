# PPTX Research Deck Skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for generating institutional-quality, high-density research and consulting PPTX decks.

## What It Does

This skill transforms structured content (reports, memos, analyses) into polished PowerPoint decks optimized for **investment research**, **equity research**, **consulting deliverables**, and **industry analysis** — not pitch or roadshow decks.

Key characteristics of generated decks:
- **Data-dense**: every content slide pairs charts/tables with analytical commentary
- **Conclusion-oriented titles**: slide titles convey findings, not generic labels
- **Native editable charts**: maximizes PptxGenJS native charts over image-based rendering
- **Clean, professional styling**: minimal borders, symmetric layouts, structured data presentation

## Workflow

The skill follows a strict 6-step pipeline with user confirmation gates at every stage:

| Step | Name | What Happens |
|------|------|--------------|
| 0 | Content Input | Ingest and assess source material sufficiency |
| 1 | Language + Format | Choose language, rendering engine, color scheme |
| 2 | Outline | Define chapter structure |
| 3 | Storyline | Write conclusion-oriented titles and key messages per slide |
| 3b | Logic Review | Fact-check claims and verify logical flow |
| 4 | Key Visuals | Design per-page layouts (chart types, tables, commentary blocks) |
| 5 | Rendering | Build PPTX chapter by chapter with QA after each |

```
Content → Format → Outline → Storyline → Review → Visuals → Render
   ↑         ↑         ↑          ↑          ↑         ↑         ↑
   └── user confirmation gate at every transition ──────────────┘
```

## Installation

### As a Claude Code Skill

Add this skill to your Claude Code configuration:

```bash
# Clone into your skills directory
git clone https://github.com/zhangxinrui127-stack/pptx-research.git ~/.claude/skills/pptx-research
```

Then use it in Claude Code with trigger phrases like:
- "Create a research deck from this report"
- "Generate equity research slides"
- "Build a consulting deliverable deck"

### Prerequisites

This skill depends on the base [`pptx` skill](https://github.com/anthropics/claude-code) infrastructure. Ensure the following are available:

- **Node.js** — for PptxGenJS rendering
- **LibreOffice** (`soffice`) — for PDF conversion and visual QA
- **pdftoppm** (poppler) — for PDF-to-image conversion
- **pdfplumber** (`pip install pdfplumber`) — for PDF content extraction
- **markitdown** (`pip install markitdown`) — for content QA

## Key Design Principles

### Content Fidelity
The deck strictly follows user-provided content. No data, statistics, or claims are invented. Content gaps are flagged explicitly.

### Informative, Not Pitch
- No giant KPI hero numbers (36pt+)
- No flashy decorative elements
- Metrics appear inline with analytical context
- Every content slide includes both visualization and commentary

### Layout & Styling
- Symmetric margins and centered content
- Minimal table borders with alternating row shading
- Font minimum 12pt for body text
- Content vertically centered with ~0.5" margins

### State Persistence
Progress is saved to `_deck_state.json` after every step, enabling resume after interruption.

## File Structure

```
SKILL.md                              # Main skill definition and global rules
references/
  step-0-content-input.md             # Content ingestion rules
  step-1-language-format.md           # Language and template selection
  step-2-outline.md                   # Chapter structure design
  step-3-storyline.md                 # Per-page storyline creation
  step-3b-storyline-review.md         # Logic review and fact-checking
  step-4-key-visuals.md               # Visual element design
  step-5-format-render.md             # Chapter-by-chapter rendering
  chart-patterns.md                   # Chart type reference and patterns
  layout-catalog.md                   # Slide layout catalog
```

## License

MIT
