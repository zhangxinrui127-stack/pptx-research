# Step 5: Chapter-by-Chapter Rendering & Final QA

## Objective

Render the deck chapter by chapter, with user confirmation after each chapter.
After all chapters are complete, perform a cross-page consistency check before
delivering the final file.

---

## Rendering Engine Setup

### PptxGenJS Path (no user template)

Before writing any code, read: `~/.claude/skills/pptx/pptxgenjs.md`

Use **accumulated generation** pattern:
- Maintain `_slides_registry.json` recording the specification for each confirmed slide
- Each time a new chapter is rendered, regenerate the entire presentation from the registry
- This ensures global consistency (fonts, colors, masters are applied uniformly)

```javascript
// Pattern: read registry, generate all slides
const pptxgen = require("pptxgenjs");
const fs = require("fs");

const registry = JSON.parse(fs.readFileSync("_slides_registry.json", "utf8"));
let pres = new pptxgen();
pres.layout = "LAYOUT_16x9";

// Define slide masters (from state: color_scheme, fonts)
// ... see layout-catalog.md for master definitions

// Generate all slides from registry
for (const slideSpec of registry.slides) {
    // ... generate each slide based on its spec
}

pres.writeFile({ fileName: "output.pptx" });
```

### XML Editing Path (user template)

Before writing any code, read: `~/.claude/skills/pptx/editing.md`

1. Unpack template: `python ~/.claude/skills/pptx/scripts/office/unpack.py template.pptx unpacked/`
2. For each chapter: duplicate appropriate layout slides, edit XML content
3. Clean: `python ~/.claude/skills/pptx/scripts/clean.py unpacked/`
4. Pack: `python ~/.claude/skills/pptx/scripts/office/pack.py unpacked/ output.pptx`

---

## Chapter Rendering Loop

```
For chapter C = 1 to N:

  1. PREPARE
     - Read storyline + visuals for chapter C from _deck_state.json
     - If C == 1: also include Cover, TOC, and Section Divider
     - If C > 1: include Section Divider for this chapter

  2. GENERATE
     - Write the rendering code (PptxGenJS or XML editing)
     - Include all slides for this chapter
     - For PptxGenJS: regenerate entire deck from _slides_registry.json + new chapter
     - Execute the code

  3. CONTENT QA
     - Run: python -m markitdown output.pptx
     - Check: all text present, no placeholder leftovers, correct data
     - If using template: grep for "xxxx|lorem|ipsum|placeholder"

  4. VISUAL QA
     - Convert: python ~/.claude/skills/pptx/scripts/office/soffice.py --headless --convert-to pdf output.pptx
     - Render: pdftoppm -jpeg -r 150 output.pdf slide
     - Launch subagent with fresh eyes to inspect slides for this chapter
     - Subagent checks: overlaps, text overflow, spacing issues, contrast, alignment

  5. SHOW TO USER
     - Display the rendered chapter's slides as images
     - Report any QA findings
     - Ask: "Chapter [C] rendered. Please review. Approve or request changes?"

  6. USER DECISION
     - If approved: update _slides_registry.json, mark chapter confirmed
     - If changes needed: iterate (modify → re-render → re-QA → show again)

  7. PERSIST
     - Update _deck_state.json:
       chapters_rendered: [..., C]
       chapters_confirmed: [..., C]
     - Update _slides_registry.json with confirmed slide specs

  8. NEXT
     - Proceed to chapter C+1
     - If all chapters done: proceed to Final QA
```

---

## Slides Registry: `_slides_registry.json`

This file captures the confirmed slide specifications for the accumulated generation pattern.

```json
{
  "global": {
    "layout": "LAYOUT_16x9",
    "color_scheme": { ... },
    "fonts": { ... },
    "slide_masters": [ ... ]
  },
  "slides": [
    {
      "id": 1,
      "chapter": 0,
      "type": "cover",
      "title": "...",
      "subtitle": "...",
      "date": "...",
      "author": "..."
    },
    {
      "id": 2,
      "chapter": 0,
      "type": "toc",
      "chapters": [ ... ]
    },
    {
      "id": 3,
      "chapter": 1,
      "type": "section_divider",
      "chapter_name": "..."
    },
    {
      "id": 4,
      "chapter": 1,
      "type": "content",
      "layout": "CHART_RIGHT",
      "title": "...",
      "outliner": null,
      "blocks": [ ... ],
      "source_line": "..."
    }
  ]
}
```

---

## Final QA: Cross-Page Consistency Check

**After ALL chapters are rendered and confirmed, perform this check before delivering.**

### 1. Number Consistency

Extract all numbers from all pages (titles, charts, tables, text) using markitdown output.

Check:
- **Same metric, same number**: If "2024 Revenue" appears on Page 3 and Page 15,
  both must show the same value
- **Arithmetic consistency**: If Page 5 says "Revenue = $5.8B" and Page 8 says
  "Revenue grew 23% from $4.7B", verify: $4.7B * 1.23 = $5.781B ≈ $5.8B ✓
- **Chart-text alignment**: Numbers in chart data labels must match numbers cited
  in text/titles on the same or related pages
- **Percentage-absolute consistency**: If "30% market share" and "market size = $100B"
  appear, implied revenue = $30B must align with any revenue figure stated

Report format:
```
Number Consistency Check
========================

✅ "Revenue $5.8B" — consistent across Pages 3, 8, 15, 22
✅ "Market share 35%" — consistent across Pages 5, 12
❌ CONFLICT: "Gross margin" — Page 7 shows 52.3%, Page 14 chart shows 53.1%
   Action: verify source and reconcile
⚠️ ARITHMETIC: Page 8 says "+23% YoY" from $4.7B, but $4.7B * 1.23 = $5.781B,
   while Page 3 title says "$5.8B" — acceptable rounding ✓
```

### 2. Conclusion Consistency

Check:
- Executive Summary conclusions match the evidence in body chapters
- No two pages reach contradictory conclusions about the same topic
- Recommendations are supported by the analysis presented

### 3. Terminology Consistency

Check:
- Same concept uses the same term throughout (not "TAM" on one page, "Total Market" on another)
- Abbreviations defined on first use
- Company/product names spelled consistently
- Units consistent (不混用 "亿元" 和 "百万元" for the same metric)

### Report and Fix

1. Generate the consistency report
2. Show to user with all findings
3. Fix any issues found
4. Re-run the check on affected pages
5. Repeat until clean

---

## Delivery

After all checks pass:

1. Update state:
```python
state["consistency_check_passed"] = True
state["current_step"] = "COMPLETE"
state["steps_completed"].append("STEP_5")
state["last_updated"] = datetime.now().isoformat()
```

2. Report to user:
```
Deck complete!

Output: [path to output.pptx]
Pages: XX total (X chapters)
Checks passed:
  ✓ Content QA (all chapters)
  ✓ Visual QA (all chapters)
  ✓ Number consistency
  ✓ Conclusion consistency
  ✓ Terminology consistency
```

3. Clean up temporary files (PDF, JPG renders) but keep:
   - `output.pptx` — the final deliverable
   - `_deck_state.json` — for reference/resume
   - `_slides_registry.json` — for future modifications
