# Layout Catalog: Research Deck Slide Archetypes

All coordinates in inches for **16:9 format** (10" x 5.625").
Standard margins: 0.5" on all sides. Content area: 9" x 4.625".

---

## Mandatory Layout Rules

### Content Density (G8)
Every content page MUST pair charts/tables with analytical commentary.
A slide with only a chart and a title is NEVER acceptable.
- Body text minimum **12pt**. Highlight key phrases with **bold** / accent color.
- Commentary: heading (14pt bold) + 3-4 bullets (12pt), each 1-2 lines.
- Content must NOT overflow slide boundaries. Vertically center content (y=1.05 to ~4.9).
- NO giant number KPIs or roadshow-style hero numbers. Use analytical tables instead.

### Symmetric Spacing (G9)
- Left and right margins from slide edge must be equal (both 0.5")
- Content blocks (charts, tables, text) must be horizontally centered or balanced
- Two-column layouts: equal column widths + equal gaps
- Tables and charts must span the full content width (9" with 0.5" margins each side)
- Never leave large unbalanced whitespace on one side

### Table Styling (G9)
- Minimal borders: NO thick outer borders, NO heavy gridlines
- Header: solid fill (primary), white bold text, NO visible cell borders
- Data rows: alternating fill (white / light gray), thin bottom-only border (0.5pt #E0E0E0)
- NO left/right cell borders — use row shading for visual separation
- Column widths must sum to the full table width (no right-side gap)
- PptxGenJS: use `border: { type: "none" }` on cells, add bottom borders selectively

---

## Common Elements (All Slides)

```
Title zone:     x=0.5, y=0.25, w=9, h=0.55,  fontSize=title_size, bold, color=text
Outliner zone:  x=0.5, y=0.80, w=9, h=0.35,  fontSize=body_size-2, color=text (60% opacity)
                (only rendered if outliner is not null)
Source line:    x=0.5, y=5.20, w=7, h=0.30,   fontSize=source_size, italic, color=999999
Page number:    x=9.2, y=5.25, w=0.5, h=0.25, fontSize=8, align=right, color=999999
Top accent:     x=0,   y=0,    w=10, h=0.06,  fill=primary (thin top border)
```

Content area starts at y=1.15 (with outliner) or y=0.85 (without).
Content area ends at y=5.10 (above source line).

---

## COVER

Dark background title slide.

```
Background:     fill=primary
Title:          x=1.0, y=1.5, w=8, h=1.2, fontSize=36, bold, color=white, align=center
Subtitle:       x=1.0, y=2.8, w=8, h=0.6, fontSize=16, color=white (80% opacity), align=center
Divider line:   x=3.5, y=3.6, w=3, h=0, line=accent, width=2
Date:           x=1.0, y=4.0, w=8, h=0.4, fontSize=12, color=white (60% opacity), align=center
Author/Team:    x=1.0, y=4.4, w=8, h=0.4, fontSize=12, color=white (60% opacity), align=center
```

No page number on cover.

---

## TOC (Table of Contents)

```
Title:          "Table of Contents" or "目录"
Content start:  y=1.2

For each chapter (i = 0, 1, 2, ...):
  Chapter number: x=0.8, y=1.2+i*0.55, w=0.6, h=0.45, fontSize=20, bold, color=primary
  Chapter name:   x=1.5, y=1.2+i*0.55, w=6, h=0.45, fontSize=14, color=text
  Page ref:       x=8.5, y=1.2+i*0.55, w=1, h=0.45, fontSize=12, color=999999, align=right
  Divider line:   x=1.5, y=1.2+i*0.55+0.45, w=7.5, h=0, line=E8E8E8, width=0.5
```

Max ~8 chapters before vertical space runs out. For more, use smaller spacing.

---

## SECTION_DIVIDER

Chapter break page with accent background.

```
Background:     fill=primary (or accent, alternating)
Chapter number: x=1.0, y=1.5, w=2, h=1.5, fontSize=72, bold, color=white (20% opacity)
Chapter name:   x=1.0, y=3.0, w=8, h=0.8, fontSize=28, bold, color=white
Subtitle:       x=1.0, y=3.9, w=8, h=0.5, fontSize=14, color=white (70% opacity)
```

No source line, no page number standard elements.

---

## CHART_RIGHT

Left text, right chart. Most versatile research layout.

```
Title zone:     standard
Left block:     x=0.5, y=1.15, w=4.2, h=3.9
  - Bullet points or analysis text
  - fontSize=body_size, left-aligned
Right block:    x=5.0, y=1.15, w=4.5, h=3.9
  - Chart (bar, line, pie, etc.)
Source line:    standard
```

---

## CHART_LEFT

Mirror of CHART_RIGHT.

```
Title zone:     standard
Left block:     x=0.5, y=1.15, w=4.5, h=3.9
  - Chart
Right block:    x=5.3, y=1.15, w=4.2, h=3.9
  - Text / bullets
Source line:    standard
```

---

## CHART_FULL

Full-width chart for data-intensive displays.

```
Title zone:     standard
Chart:          x=0.5, y=1.15, w=9, h=3.6
  - Any chart type, full width
Callout:        x=0.5, y=4.85, w=9, h=0.30
  - Optional key takeaway text, fontSize=10, italic, color=primary
Source line:    standard
```

---

## TWO_CHARTS

Side-by-side charts for comparison.

```
Title zone:     standard
Left chart:     x=0.5, y=1.15, w=4.3, h=3.5
Left label:     x=0.5, y=4.70, w=4.3, h=0.3, fontSize=10, bold, align=center
Right chart:    x=5.2, y=1.15, w=4.3, h=3.5
Right label:    x=5.2, y=4.70, w=4.3, h=0.3, fontSize=10, bold, align=center
Source line:    standard
```

---

## TABLE_FULL

Full-width data table.

```
Title zone:     standard
Table:          x=0.5, y=1.15, w=9, h=auto (fit content)
  - Header row: fill=primary, color=white, bold, fontSize=10
  - Data rows: alternating fill (white / F8F9FA), fontSize=10
  - Border: 0.5pt, color=E0E0E0
Source line:    standard
```

---

## TABLE_COMMENTARY

Table on top, analysis text below.

```
Title zone:     standard
Table:          x=0.5, y=1.15, w=9, h=2.5 (compact)
Analysis:       x=0.5, y=3.85, w=9, h=1.2
  - 2-3 bullet points interpreting the table data
  - fontSize=body_size-1
Source line:    standard
```

---

## KPI_ROW

3-5 large KPI numbers in a row. High-impact summary page.

```
Title zone:     standard

For N KPIs (3-5), evenly spaced:
  kpi_width = 9 / N
  For each KPI (i = 0, 1, ...):
    x = 0.5 + i * kpi_width

    Value:      x, y=1.8, w=kpi_width, h=0.8, fontSize=42, bold, color=primary, align=center
    Label:      x, y=2.6, w=kpi_width, h=0.4, fontSize=12, color=text, align=center
    Delta:      x, y=3.0, w=kpi_width, h=0.35, fontSize=11, color=green/red, align=center
                (e.g., "+23% YoY" in green, "-5% QoQ" in red)

Optional: vertical divider lines between KPIs
  x = 0.5 + i * kpi_width, y=1.5, h=2.2, line=E0E0E0, width=0.5
```

---

## QUAD

2x2 grid for multi-dimensional comparison.

```
Title zone:     standard

Top-left:       x=0.5,  y=1.15, w=4.2, h=1.85
Top-right:      x=5.0,  y=1.15, w=4.5, h=1.85
Bottom-left:    x=0.5,  y=3.15, w=4.2, h=1.85
Bottom-right:   x=5.0,  y=3.15, w=4.5, h=1.85

Each quadrant has:
  Mini-title:   top of quadrant, fontSize=12, bold, color=primary
  Content:      chart, table, or bullets below mini-title

Optional: divider lines
  Horizontal:   x=0.5, y=3.10, w=9, line=E0E0E0
  Vertical:     x=4.85, y=1.15, h=3.85, line=E0E0E0
```

---

## BULLETS_DENSE

Multi-column categorized bullet points.

```
Title zone:     standard

For 2 columns:
  Left:         x=0.5, y=1.15, w=4.2, h=3.9
  Right:        x=5.0, y=1.15, w=4.5, h=3.9

For 3 columns:
  Col 1:        x=0.5, y=1.15, w=2.8, h=3.9
  Col 2:        x=3.6, y=1.15, w=2.8, h=3.9
  Col 3:        x=6.7, y=1.15, w=2.8, h=3.9

Each column:
  Column header: bold, fontSize=body_size, color=primary, underline or accent border
  Bullet items:  fontSize=body_size-1, bullet=true
```

---

## WATERFALL

Full-width waterfall chart page.

```
Title zone:     standard
Chart:          x=0.5, y=1.15, w=9, h=3.3
  - Waterfall (simulated stacked bar, see chart-patterns.md)
Annotations:    x=0.5, y=4.55, w=9, h=0.5
  - Key bridge components labeled, fontSize=10
Source line:    standard
```

---

## SENSITIVITY

Sensitivity / scenario analysis matrix.

```
Title zone:     standard
Assumptions:    x=0.5, y=1.15, w=9, h=0.4
  - "Base case highlighted. Rows: [X variable]. Columns: [Y variable]."
  - fontSize=10, italic
Table:          x=1.0, y=1.65, w=8, h=3.0
  - Colored matrix (see chart-patterns.md, sensitivity pattern)
  - Base case cell: bold border
Source line:    standard
```

---

## APPENDIX

Dense reference data page. Maximizes information density.

```
Title zone:     standard (title includes "Appendix" prefix)
Content:        x=0.3, y=1.0, w=9.4, h=4.2  (tighter margins for density)
  - Can contain: dense table, multi-chart, methodology notes
  - fontSize=9-10 (smaller for density)
Source line:    standard
```

---

## Layout Selection Quick Reference

| If the page needs... | Use |
|---------------------|-----|
| One chart + text explanation | CHART_RIGHT or CHART_LEFT |
| One data-heavy chart, minimal text | CHART_FULL |
| Two charts side by side | TWO_CHARTS |
| Big headline numbers | KPI_ROW |
| Data table as main content | TABLE_FULL |
| Table + interpretation | TABLE_COMMENTARY |
| 4 related items compared | QUAD |
| Categorized text points | BULLETS_DENSE |
| Revenue/cost bridge | WATERFALL |
| Scenario matrix | SENSITIVITY |
| Reference data | APPENDIX |
| Chapter start | SECTION_DIVIDER |
