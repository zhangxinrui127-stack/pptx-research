# Chart Patterns: Native PPTX Chart Recipes

All charts below use PptxGenJS and produce **editable** native PPTX charts.
Before using any pattern, read `~/.claude/skills/pptx/pptxgenjs.md` for API details.

**Critical reminders from pptxgenjs.md:**
- NEVER use `#` in hex colors (causes corruption)
- NEVER encode opacity in hex strings (use `opacity` property)
- NEVER reuse option objects across calls (PptxGenJS mutates them — use factory functions)

---

## Option Factory Pattern

Always wrap reusable options in factory functions:

```javascript
const makeChartArea = () => ({
  fill: { color: "FFFFFF" },
  roundedCorners: true
});

const makeGridLine = () => ({
  color: "E8E8E8", size: 0.5
});

const makeNoGrid = () => ({
  style: "none"
});
```

---

## 1. Grouped Bar Chart (Most Common)

For period-over-period comparison, segment breakdown, peer comparison.

```javascript
slide.addChart(pres.charts.BAR, [
  { name: "2023A", labels: ["Segment A", "Segment B", "Segment C"], values: [120, 85, 65] },
  { name: "2024E", labels: ["Segment A", "Segment B", "Segment C"], values: [145, 92, 78] }
], {
  x: 0.5, y: 1.2, w: 9, h: 3.5,
  barDir: "col",
  barGrouping: "clustered",
  chartColors: [scheme.primary, scheme.secondary],
  chartArea: makeChartArea(),
  catAxisLabelColor: "64748B",
  catAxisLabelFontSize: 10,
  valAxisLabelColor: "64748B",
  valAxisLabelFontSize: 9,
  valGridLine: makeGridLine(),
  catGridLine: makeNoGrid(),
  showValue: true,
  dataLabelPosition: "outEnd",
  dataLabelColor: "1E293B",
  dataLabelFontSize: 9,
  showLegend: true,
  legendPos: "b",
  legendFontSize: 9,
});
```

---

## 2. Stacked Bar Chart

For composition over time, share breakdown.

```javascript
slide.addChart(pres.charts.BAR, [
  { name: "Product A", labels: years, values: [40, 45, 52, 58, 63] },
  { name: "Product B", labels: years, values: [30, 32, 35, 38, 42] },
  { name: "Product C", labels: years, values: [20, 23, 28, 32, 35] }
], {
  x: 0.5, y: 1.2, w: 9, h: 3.5,
  barDir: "col",
  barGrouping: "stacked",  // or "percentStacked" for 100% stacked
  chartColors: [scheme.primary, scheme.secondary, scheme.accent],
  chartArea: makeChartArea(),
  valGridLine: makeGridLine(),
  catGridLine: makeNoGrid(),
  showValue: true,
  dataLabelPosition: "center",
  dataLabelColor: "FFFFFF",
  dataLabelFontSize: 8,
  showLegend: true,
  legendPos: "b",
});
```

---

## 3. Line Chart

For trends, time series, growth trajectories.

```javascript
slide.addChart(pres.charts.LINE, [
  { name: "Revenue", labels: quarters, values: [100, 108, 115, 125, 132, 140, 155, 168] },
  { name: "Industry Avg", labels: quarters, values: [100, 104, 108, 112, 116, 120, 125, 130] }
], {
  x: 0.5, y: 1.2, w: 9, h: 3.5,
  lineSize: 2.5,
  lineSmooth: false,  // true for smoothed curves
  chartColors: [scheme.primary, scheme.accent],
  chartArea: makeChartArea(),
  valGridLine: makeGridLine(),
  catGridLine: makeNoGrid(),
  catAxisLabelColor: "64748B",
  valAxisLabelColor: "64748B",
  showMarker: true,
  markerSize: 5,
  showLegend: true,
  legendPos: "b",
});
```

---

## 4. Combo Chart (Bar + Line)

For revenue (bar) + margin % (line) on dual axes.

```javascript
// PptxGenJS supports multi-type charts via chartTypes array
slide.addChart(
  // Primary chart type
  pres.charts.BAR,
  // Primary data (bars)
  [{ name: "Revenue ($M)", labels: years, values: [450, 520, 610, 720, 850] }],
  {
    x: 0.5, y: 1.2, w: 9, h: 3.5,
    barDir: "col",
    chartColors: [scheme.primary],
    chartArea: makeChartArea(),
    valGridLine: makeGridLine(),
    catGridLine: makeNoGrid(),
    showValue: true,
    dataLabelPosition: "outEnd",
    showLegend: true,
    legendPos: "b",
    // Add secondary series as line
    // Note: PptxGenJS combo charts use the `secondaryCatAxis` and `secondaryValAxis` approach
  }
);

// Alternative: generate bar and line as separate charts, position overlapping
// This gives more control but requires careful alignment
```

---

## 5. Pie / Donut Chart

For single-point composition (market share, revenue mix).

```javascript
slide.addChart(pres.charts.PIE, [
  {
    name: "Market Share",
    labels: ["Company A", "Company B", "Company C", "Others"],
    values: [35, 25, 18, 22]
  }
], {
  x: 5, y: 1, w: 4.5, h: 3.5,
  chartColors: [scheme.primary, scheme.secondary, scheme.accent, "CCCCCC"],
  showPercent: true,
  showLegend: true,
  legendPos: "b",
  legendFontSize: 9,
  dataLabelColor: "1E293B",
  dataLabelFontSize: 10,
});

// Donut variant
slide.addChart(pres.charts.DOUGHNUT, data, {
  ...options,
  holeSize: 50,  // percentage of donut hole
});
```

---

## 6. Waterfall Chart (Simulated)

For bridge analysis (revenue decomposition, margin walk, etc.).
Simulated using a stacked bar with an invisible base segment.

```javascript
// Example: Revenue bridge from 2023 to 2024
// Components: Base(2023) + Volume + Price + Mix - Currency = Total(2024)
const categories = ["2023A", "Volume", "Price", "Mix", "FX Impact", "2024E"];

// Calculate invisible base for each bar
// Totals:    100,  +15,  +8,   +3,   -6,    120
// Base:       0,   100,  115,  123,  126,    0
// Positive:  100,   15,    8,    3,    0,   120
// Negative:   0,    0,    0,    0,    6,     0

const baseValues =     [0,   100, 115, 123, 120,   0];   // invisible spacer
const positiveValues = [100,  15,   8,   3,   0, 120];   // green bars
const negativeValues = [0,     0,   0,   0,   6,   0];   // red bars (hanging down)

slide.addChart(pres.charts.BAR, [
  { name: "Base",     labels: categories, values: baseValues },
  { name: "Increase", labels: categories, values: positiveValues },
  { name: "Decrease", labels: categories, values: negativeValues }
], {
  x: 0.5, y: 1.2, w: 9, h: 3.5,
  barDir: "col",
  barGrouping: "stacked",
  chartColors: [
    "FFFFFF",       // Base: white/transparent (invisible)
    "2E8B57",       // Increase: green
    "DC3545"        // Decrease: red
  ],
  chartArea: makeChartArea(),
  valGridLine: makeGridLine(),
  catGridLine: makeNoGrid(),
  showValue: true,
  dataLabelPosition: "center",
  showLegend: false,  // Hide legend (base series is invisible)
});

// Override: make base series invisible by setting its border to none
// Note: The "Base" series appears white; if chart background is also white, it's invisible
// For non-white backgrounds, adjust base color to match
```

---

## 7. Horizontal Bar Chart

For rankings, comparisons sorted by value.

```javascript
slide.addChart(pres.charts.BAR, [
  {
    name: "Revenue ($B)",
    labels: ["Company A", "Company B", "Company C", "Company D", "Company E"],
    values: [58, 42, 35, 28, 21]
  }
], {
  x: 0.5, y: 1.2, w: 9, h: 3.5,
  barDir: "bar",  // horizontal
  chartColors: [scheme.primary],
  chartArea: makeChartArea(),
  valGridLine: makeNoGrid(),
  catGridLine: makeNoGrid(),
  showValue: true,
  dataLabelPosition: "outEnd",
  dataLabelColor: "1E293B",
  showLegend: false,
});
```

---

## 8. Scatter Chart

For correlation analysis.

```javascript
slide.addChart(pres.charts.SCATTER, [
  {
    name: "Companies",
    values: [
      { x: 15, y: 35 },  // Company A: 15% growth, 35% margin
      { x: 22, y: 28 },
      { x: 8, y: 42 },
      { x: 30, y: 20 },
    ]
  }
], {
  x: 0.5, y: 1.2, w: 9, h: 3.5,
  chartColors: [scheme.primary],
  chartArea: makeChartArea(),
  showLegend: false,
  catAxisTitle: "Revenue Growth (%)",
  valAxisTitle: "Gross Margin (%)",
});
```

---

## 9. Sensitivity Matrix (Table-Based)

For scenario analysis. Uses `addTable()` with conditional color fills.

```javascript
// Sensitivity: EPS under different revenue growth and margin assumptions
const header = ["", "Margin 48%", "Margin 50%", "Margin 52%", "Margin 54%"];
const rows = [
  ["Growth 10%", "$2.10", "$2.25", "$2.40", "$2.55"],
  ["Growth 15%", "$2.35", "$2.52", "$2.68", "$2.85"],
  ["Growth 20%", "$2.60", "$2.78", "$2.96", "$3.15"],
  ["Growth 25%", "$2.85", "$3.05", "$3.25", "$3.45"],
];

// Color function: green for high, yellow for mid, red for low
function sensColor(value) {
  const v = parseFloat(value.replace("$", ""));
  if (v >= 3.0) return "C6EFCE";  // green
  if (v >= 2.5) return "FFEB9C";  // yellow
  return "FFC7CE";                 // red
}

const tableData = [
  header.map(h => ({ text: h, options: { bold: true, fill: { color: scheme.primary }, color: "FFFFFF", fontSize: 10 } })),
  ...rows.map(row => [
    { text: row[0], options: { bold: true, fill: { color: "F0F0F0" }, fontSize: 10 } },
    ...row.slice(1).map(cell => ({
      text: cell,
      options: { fill: { color: sensColor(cell) }, align: "center", fontSize: 10 }
    }))
  ])
];

slide.addTable(tableData, {
  x: 1.5, y: 1.5, w: 7, h: 2.5,
  border: { pt: 0.5, color: "D0D0D0" },
  colW: [1.5, 1.3, 1.3, 1.3, 1.3],
});
```

---

## Source Line Pattern

Every chart/table slide should have a source citation:

```javascript
slide.addText("Source: Company filings, IDC Tracker 2024", {
  x: 0.5, y: 5.2, w: 9, h: 0.3,
  fontSize: 8,
  color: "999999",
  fontFace: fonts.body,
  italic: true,
});
```
