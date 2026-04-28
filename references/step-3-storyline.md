# Step 3: Storyline (Per-Page Definition)

## Objective

Define the storyline for every page in the deck: title, optional outliner (subtitle),
and key message. This is the narrative backbone of the entire deck.

---

## Terminology

### Title (Required — every page)
A **conclusion-oriented full sentence** that communicates the page's analytical finding.
The title is displayed prominently on each slide.

**Good titles:**
- "2024年全球半导体市场规模达5,884亿美元，同比增长19.0%"
- "Company A's gross margin expanded 340bps driven by product mix shift"
- "三大驱动因素推动行业渗透率从12%提升至28%"

**Bad titles (avoid):**
- "Revenue Overview" (topic label, not a finding)
- "Market Analysis" (no information)
- "Comparison" (vague)

### Outliner (Optional — subtitle)
A supplementary subtitle used **only when page information complexity is high**.
It narrows scope or provides context that the title alone cannot convey.

- Not every page needs an outliner
- Use when: the title states a conclusion, but the scope needs clarification
- Example: Title = "头部三家企业占据70%市场份额", Outliner = "按2024年收入口径，含海外业务"

### Key Message
The **core argument, evidence, or content** this page aims to present.
This is an internal planning field — not displayed on the slide verbatim.
It will be decomposed into visual elements in Step 4.

Key message should describe:
- What the reader should take away from this page
- What data/evidence supports the title's claim
- What comparisons, trends, or patterns are shown

---

## Generation Process

For each chapter in the confirmed outline:

1. Read the relevant section of the source content
2. Identify distinct analytical points (each becomes one page)
3. For each page, formulate:
   - title: the key finding/conclusion in one sentence
   - outliner: only if complexity warrants it (set to `null` otherwise)
   - key message: what content/data/evidence supports the title

### Page Budget

Respect the estimated page count from Step 2's outline. If the content naturally
requires more or fewer pages, adjust and note the change.

### Narrative Flow

Within each chapter, pages should follow a logical progression:
- Context/background → Analysis → Finding → Implication
- Or: Question → Evidence → Answer → So-what

Across chapters, the sequence should tell a coherent story that builds
toward the deck's overall conclusion.

---

## Present to User

Group by chapter, number sequentially:

```
Chapter 1: [Chapter Name]

  Page 1 — Title: "..."
           Outliner: (none)
           Key Message: ...

  Page 2 — Title: "..."
           Outliner: "..."
           Key Message: ...

  Page 3 — Title: "..."
           Outliner: (none)
           Key Message: ...

Chapter 2: [Chapter Name]

  Page 4 — Title: "..."
  ...

Total: XX pages

Please review each page's title, outliner, and key message.
You can adjust titles, add/remove pages, reorder, or modify key messages.
```

---

## User Adjustments

Common feedback:
- Title not conclusion-oriented enough → rephrase to include the finding
- Title too long → split into title + outliner
- Missing page for an important point → add a page
- Two pages cover similar ground → merge or differentiate
- Key message doesn't match title → realign
- Order within chapter feels off → reorder

Iterate until user confirms the complete storyline.

---

## Write State

```python
state["current_step"] = "STEP_3B_REVIEW"
state["steps_completed"].append("STEP_3")
state["storyline"] = [
    {
        "chapter": 1,
        "page": 1,
        "title": "...",
        "outliner": null,  # or "subtitle text"
        "key_message": "..."
    },
    # ... all pages
]
state["last_updated"] = datetime.now().isoformat()
```

Proceed to Step 3b (Storyline Logic Review).
**Do NOT proceed to Step 4 (Key Visual Elements) — logic review must happen first.**
