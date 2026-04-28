# Step 1: Language, Format & Template Preview

## Objective

Determine the output language, collect format preferences (or analyze user template),
and generate 5-10 template preview pages for user confirmation.

---

## 1.1 Language Selection

Ask the user:
```
What language should the deck be in?
1. 中文 (Chinese)
2. English
```

### Locale Defaults

| Setting | Chinese | English |
|---------|---------|---------|
| Title font | Microsoft YaHei Bold | Arial Black |
| Body font | Microsoft YaHei | Calibri |
| Title size | 24-28pt | 28-32pt |
| Body size | 12-14pt | 12-14pt |
| Source/footnote | 8-9pt | 8-9pt |
| Page number | Right-aligned, 8pt | Right-aligned, 8pt |

---

## 1.2 Template Decision

Ask the user:
```
Do you have a PPTX template (corporate/team template) you'd like to use?
- If yes: provide the .pptx file path
- If no: I'll collect your style preferences and generate a custom template
```

### Path A: User Provides Template

1. Analyze template:
   ```bash
   python ~/.claude/skills/pptx/scripts/thumbnail.py <template.pptx>
   python -m markitdown <template.pptx>
   ```
2. Read the thumbnail output to understand available slide layouts
3. Map template layouts to research deck layout types (see layout-catalog.md)
4. Report findings to user:
   "Your template has N layouts. I've mapped them as follows: ..."
5. Set `rendering_engine: "xml_editing"` in state
6. Generate 5 sample pages using the template layouts with dummy research content

### Path B: No Template — Collect Style Preferences

1. Present 3 preset research deck color schemes:

**Scheme A — Midnight Executive (classic research)**
| Role | Color | Hex |
|------|-------|-----|
| Primary (headers, dark bg) | Navy | `1E2761` |
| Secondary (charts, accents) | Steel Blue | `4A7FB5` |
| Accent (highlights, callouts) | Gold | `D4A843` |
| Text | Charcoal | `2D2D2D` |
| Background | White | `FFFFFF` |

**Scheme B — Teal Trust (modern consulting)**
| Role | Color | Hex |
|------|-------|-----|
| Primary | Deep Teal | `065A60` |
| Secondary | Teal | `0E9AA7` |
| Accent | Warm Amber | `E8A838` |
| Text | Dark Gray | `1E1E1E` |
| Background | Off-white | `F8F9FA` |

**Scheme C — Charcoal Minimal (minimalist)**
| Role | Color | Hex |
|------|-------|-----|
| Primary | Charcoal | `36454F` |
| Secondary | Slate | `6C7A89` |
| Accent | Coral | `E74C3C` |
| Text | Near-black | `212121` |
| Background | Light Gray | `F5F5F5` |

2. User selects a scheme (or provides custom colors)
3. Confirm font preferences (offer locale defaults as the recommended option)
4. Confirm font sizes (title / body / source / page number)
5. Set `rendering_engine: "pptxgenjs"` in state

---

## 1.3 Template Preview Generation

Generate 5-10 template preview pages demonstrating the deck's visual identity.

### Preview Pages (PptxGenJS path)

Generate a single `_template_preview.pptx` with these pages:

| # | Layout | Content |
|---|--------|---------|
| 1 | **Cover** | Title + subtitle + date + author placeholder, dark background |
| 2 | **Table of Contents** | Numbered chapter list with page refs |
| 3 | **Section Divider** | Chapter number + title on accent background |
| 4 | **Chart-Right** | Left: title + 4 bullet points. Right: sample bar chart |
| 5 | **Full Chart** | Title + full-width grouped bar chart + source line |
| 6 | **Full Table** | Title + data table (6 cols x 8 rows) + source line |
| 7 | **KPI Row** | Title + 4 large KPI numbers with YoY delta |
| 8 | **Two Charts** | Title + line chart (left) + bar chart (right) |

Use dummy but realistic research data (e.g., "Revenue", "Gross Margin", "EBITDA").

### Preview Pages (Template path)

Generate 5 pages reusing the template's layouts with dummy research content.

### Show to User

```bash
python ~/.claude/skills/pptx/scripts/office/soffice.py --headless --convert-to pdf _template_preview.pptx
pdftoppm -jpeg -r 150 _template_preview.pdf template-slide
```

Show the resulting images to the user. Ask:
```
Here are the template preview pages. Please review:
- Colors and contrast
- Font choices and sizes
- Layout spacing and margins
- Overall visual style

Would you like any adjustments, or shall we proceed with this style?
```

### Iterate

If user requests changes → adjust and regenerate preview → show again.
Repeat until user confirms.

---

## 1.4 Write State

```python
state["current_step"] = "STEP_2_OUTLINE"
state["steps_completed"].append("STEP_1")
state["language"] = "<Chinese|English>"
state["rendering_engine"] = "<pptxgenjs|xml_editing>"
state["template_path"] = "<path_or_null>"
state["color_scheme"] = {
    "primary": "...", "secondary": "...", "accent": "...",
    "text": "...", "bg": "..."
}
state["fonts"] = {
    "title": "...", "body": "...",
    "title_size": 26, "body_size": 13, "source_size": 8
}
state["last_updated"] = datetime.now().isoformat()
# Write to _deck_state.json
```

Proceed to Step 2.
