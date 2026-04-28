# Step 4: Key Visual Elements (Per-Page Layout)

## Objective

For each page, determine the layout type and decompose the key message into
concrete visual elements (charts, tables, bullets, diagrams). This step builds
on the storyline confirmed in Step 3/3b.

---

## Process

For each page in the confirmed storyline:

1. Read the page's title, outliner, and key message
2. Select a layout from the layout catalog (see [layout-catalog.md](layout-catalog.md))
3. Decompose the key message into visual blocks
4. Specify what goes in each block

---

## Layout Selection Guidelines

Match layout to content type:

| Content Pattern | Recommended Layout |
|----------------|-------------------|
| Single chart with commentary | `CHART_RIGHT` or `CHART_LEFT` |
| Full-width chart (data-intensive) | `CHART_FULL` |
| Two metrics compared side-by-side | `TWO_CHARTS` |
| 3-5 KPI numbers with trends | `KPI_ROW` |
| Data table with analysis | `TABLE_FULL` or `TABLE_COMMENTARY` |
| Multiple related points (categorized) | `QUAD` (2x2) or `BULLETS_DENSE` |
| Bridge / decomposition analysis | `WATERFALL` |
| Sensitivity / scenario analysis | `SENSITIVITY` |
| Dense reference data | `APPENDIX` |
| Chapter transition | `SECTION_DIVIDER` |

**Avoid repeating the same layout on consecutive pages.** Vary layouts for visual rhythm.

---

## Block Specification

For each block on a page, specify:

### Chart Blocks
```
Block: [position, e.g., "right half"]
Type: Bar chart (grouped, vertical)
Data: Revenue by segment (2020-2025E), 4 segments x 6 years
Source: User content, Section 2, Table 3
Editable: Yes (native PptxGenJS chart)
```

### Table Blocks
```
Block: [position]
Type: Data table
Columns: Company | Revenue | Margin | Market Share | YoY Growth
Rows: Top 5 competitors
Highlight: Conditional color on Market Share column
Editable: Yes
```

### Text/Bullet Blocks
```
Block: [position]
Type: Bullet points
Content: 3-4 key findings from the analysis
- Finding 1: ...
- Finding 2: ...
- Finding 3: ...
```

### KPI Blocks
```
Block: [position]
Type: Large KPI number
Value: $5.8B
Label: 2024 Revenue
Delta: +23% YoY
Color: Green (positive)
```

### Diagram Blocks
```
Block: [position]
Type: Process flow / Value chain
Elements: 5 stages with arrows
Content: Raw Material → Manufacturing → Distribution → Retail → End User
Rendering: PptxGenJS shapes + connectors (editable)
```

### Image Blocks
```
Block: [position]
Type: Background / decorative image
Description: Abstract technology background
Rendering: Image generation (not editable in PPT)
```

---

## Chart Type Selection

Refer to [chart-patterns.md](chart-patterns.md) for implementation details.

| Analytical Purpose | Chart Type | Notes |
|-------------------|------------|-------|
| Trend over time | Line chart | Use for 5+ periods |
| Period comparison | Grouped bar (vertical) | Use for 2-6 periods |
| Composition / share | Stacked bar or Pie | Stacked bar for time series, Pie for single point |
| Ranking | Horizontal bar | Sort descending |
| Correlation | Scatter | With trend line if appropriate |
| Bridge / decomposition | Waterfall | Simulated via stacked bar |
| Sensitivity analysis | Colored matrix table | Conditional fills red → yellow → green |
| Dual metric | Combo chart | Bar (left axis) + Line (right axis) |
| Distribution | Histogram (bar chart) | With frequency bins |

---

## Present to User

For each page, present the visual specification:

```
Page 5 — "头部三家企业占据70%市场份额"
  Layout: CHART_RIGHT
  Left block: Bullet points
    - Top 3 companies and their market positions
    - Key competitive advantages of each
    - Market share trajectory (gaining/losing)
  Right block: Pie chart
    - Data: Market share by company (Top 3 + Others)
    - Labels: Company name + percentage
    - Editable: Yes (native PPTX chart)
  Source line: "Source: IDC Tracker, 2024"

Page 6 — "Company A的毛利率持续领先行业均值"
  Layout: TWO_CHARTS
  Left block: Grouped bar chart
    - Data: Gross margin by quarter (Company A vs. Industry avg)
    - 8 quarters (Q1'23 - Q4'24)
  Right block: Waterfall chart
    - Data: Gross margin bridge (Volume → Mix → Pricing → Cost → Total)
  Source line: "Source: Company filings, Industry reports"
```

Ask user to review and confirm each page's visual specification.
User can adjust:
- Layout type
- Block content and position
- Chart type selection
- Which blocks should be charts vs. tables vs. bullets
- Data sources and scope

---

## Write State

```python
state["current_step"] = "STEP_5_RENDER"
state["steps_completed"].append("STEP_4")
state["visuals"] = [
    {
        "chapter": 1,
        "page": 1,
        "layout": "KPI_ROW",
        "blocks": [
            {"position": "center", "type": "kpi", "count": 4, "data": "..."},
        ],
        "source_line": "Source: ..."
    },
    # ... all pages
]
state["last_updated"] = datetime.now().isoformat()
```

Proceed to Step 5 (Rendering).
