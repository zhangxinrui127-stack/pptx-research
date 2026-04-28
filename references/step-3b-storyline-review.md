# Step 3b: Storyline Logic Review & Fact-Check

## Objective

Before determining visual elements (Step 4), validate that the storyline is logically
sound and factually accurate. This is a mandatory gate — if storyline changes here,
it avoids wasted work on visual element design.

**Rationale:** If titles or key messages change after this review, every affected page's
visual elements would need redesigning. Catching issues now prevents downstream rework.

---

## Part A: Storytelling Logic Review

### Process

1. **Concatenate the narrative**: Take all page titles (+ outliners where present) and
   read them sequentially as a continuous narrative.

2. **Check against consulting storytelling framework:**

   | Check | What to Look For | Example Issue |
   |-------|------------------|---------------|
   | **Narrative arc** | Does the deck follow a complete arc? (Problem → Analysis → Insight → Recommendation) | Deck jumps to recommendations without establishing the problem |
   | **Chapter transitions** | Does each chapter logically follow the previous one? | Market analysis chapter appears after company deep-dive (should be before) |
   | **Logical flow within chapters** | Do pages within a chapter build on each other? | Page 5 references a concept not introduced until Page 8 |
   | **Evidence gaps** | Does every conclusion have supporting evidence on a preceding or same page? | Title claims "30% cost reduction" but no page shows the cost analysis |
   | **Redundancy** | Are there pages making essentially the same point? | Pages 6 and 12 both discuss market share with same data |
   | **Missing links** | Are there logical jumps that require intermediate steps? | Goes from "market is growing" to "Company A will dominate" without competitive analysis |
   | **So-what test** | Does each page contribute to the deck's overall argument? | A page on "company history" in an industry analysis deck |

3. **Generate the logic review report:**

```
Storyline Logic Review Report
==============================

Overall narrative arc: [Complete / Incomplete — describe gap]

Issue 1: [LOGIC GAP] Pages 8-9
  Problem: The title on Page 9 ("市场集中度将进一步提升") is not supported by
  the preceding pages. No competitive dynamics analysis precedes this claim.
  Suggestion: Add a page between 8 and 9 analyzing consolidation drivers.

Issue 2: [REDUNDANCY] Pages 5 and 14
  Problem: Both pages discuss TAM sizing with overlapping data.
  Suggestion: Merge into one page or differentiate scope (global vs. domestic).

Issue 3: [WEAK TRANSITION] Chapter 2 → Chapter 3
  Problem: Chapter 2 ends with industry trends, Chapter 3 starts with
  company financials. The jump is abrupt.
  Suggestion: Add a transitional page positioning the company within the
  industry context established in Chapter 2.

No issues found: [list pages that passed all checks]
```

4. **Discuss with user** and iterate until all issues are resolved.

---

## Part B: Title Fact-Check

### Process

1. **Extract factual claims**: Scan all titles and key messages for specific numbers,
   percentages, rankings, market sizes, dates, or quantitative claims.

2. **Categorize each claim:**

   | Category | Example |
   |----------|---------|
   | Market size / value | "市场规模达1,200亿元" |
   | Growth rate | "CAGR 15.3% (2020-2024)" |
   | Market share / ranking | "Company A ranks #2 globally" |
   | Financial metric | "Revenue grew 23% YoY to $5.8B" |
   | Percentage / ratio | "渗透率从12%提升至28%" |
   | Absolute count | "全球有超过5,000家供应商" |

3. **Verify each claim using web-search:**

   For each factual claim:
   - Search for the specific metric with its time period
   - Cross-reference with at least one authoritative source
   - Check: Is the number correct? Is the time basis correct? Is the unit/scope correct?

4. **Generate the fact-check report:**

```
Fact-Check Report
=================

Page 3 — "2024年全球半导体市场规模达5,884亿美元"
  ✅ VERIFIED — WSTS reports $588.4B for 2024 (matches)
  Source: WSTS press release, Dec 2024

Page 5 — "Company A市场份额约35%"
  ⚠️ UNCERTAIN — Found conflicting data:
  - Source A: 32% (by revenue, 2024)
  - Source B: 37% (by shipment volume, 2023)
  Action needed: Clarify metric basis (revenue vs. volume) and year

Page 8 — "行业CAGR达到25% (2020-2025E)"
  ❌ CONFLICT — Multiple sources suggest 18-22% CAGR for this period
  - IDC: 19.5%
  - Gartner: 21.2%
  Action needed: Verify source or adjust figure

Page 12 — "毛利率同比提升340bps"
  ✅ VERIFIED (from user's source content — internal data, not publicly verifiable)
  Note: Sourced from user-provided report, treated as authoritative

Claims from user-provided content (not web-verifiable):
  Pages 15, 16, 18 — Company-specific financials from user's report
  → Treated as authoritative per user's source
```

5. **Discuss findings with user:**
   - ✅ items: no action needed
   - ⚠️ items: ask user to clarify or confirm
   - ❌ items: ask user to correct or provide source

---

## Gate Decision

Both parts must pass before proceeding:

| Check | Status | Action |
|-------|--------|--------|
| Logic review | All issues resolved | ✅ Proceed |
| Logic review | Open issues remain | ❌ Iterate with user |
| Fact-check | All claims verified or user-confirmed | ✅ Proceed |
| Fact-check | Unresolved conflicts | ❌ Iterate with user |

---

## Write State

```python
state["current_step"] = "STEP_4_VISUALS"
state["steps_completed"].append("STEP_3B")
state["storyline_review"] = {
    "logic_passed": True,
    "fact_check_passed": True,
    "fact_check_results": [
        {"page": 3, "claim": "...", "status": "verified", "source": "..."},
        {"page": 5, "claim": "...", "status": "user_confirmed", "note": "..."},
        # ...
    ]
}
# Also update storyline if titles/pages were modified during review
state["storyline"] = [...]  # updated storyline
state["last_updated"] = datetime.now().isoformat()
```

Proceed to Step 4.
