# Step 2: Outline (Chapter Structure)

## Objective

Generate a chapter-level outline from the user's content, including chapter names
and estimated page counts. User confirms before proceeding.

---

## Generate Outline

Analyze the source content and propose a chapter structure.

### Mandatory Structural Pages

Every research deck includes these (not counted as content chapters):
- **Cover** (1 page): Title, subtitle, date, author/team
- **Table of Contents** (1 page): Chapter listing with page numbers
- **Disclaimer / Appendix** (1-2 pages): Data sources, legal disclaimers, methodology notes

### Content Chapters

Map the source document's sections to deck chapters. Guidelines:

- Each chapter should have a coherent analytical theme
- Estimate 3-12 pages per chapter (very short chapters should be merged)
- Each page should carry one distinct analytical point
- Chapter names should be informative, not generic
  - Good: "Market Size & Growth Drivers", "Competitive Landscape Analysis"
  - Bad: "Chapter 1", "Background"

### Page Count Estimation

| Content Density | Pages per section |
|----------------|-------------------|
| Executive summary / key findings | 2-4 pages |
| Market/industry overview with data | 5-10 pages |
| Company/product deep dive | 6-12 pages |
| Financial analysis with charts | 4-8 pages |
| Competitive comparison | 3-6 pages |
| Conclusion / recommendations | 2-4 pages |

---

## Present to User

Format the outline clearly:

```
Proposed Deck Outline (Total: ~XX pages)

Cover (1 page)
Table of Contents (1 page)

Chapter 1: [Name] — est. X pages
  Key topics: ...
Chapter 2: [Name] — est. Y pages
  Key topics: ...
Chapter 3: [Name] — est. Z pages
  Key topics: ...
...

Disclaimer / Appendix (1-2 pages)

Would you like to adjust the chapter structure?
You can: reorder, merge, split, add, or remove chapters.
```

---

## User Adjustments

Common adjustments:
- Merge two related chapters into one
- Split a large chapter into sub-chapters
- Reorder chapters for better narrative flow
- Add a chapter the content supports but wasn't extracted
- Remove a chapter that isn't needed

Iterate until user confirms.

---

## Write State

```python
state["current_step"] = "STEP_3_STORYLINE"
state["steps_completed"].append("STEP_2")
state["outline"] = [
    {"chapter": 0, "name": "Cover", "est_pages": 1, "type": "structural"},
    {"chapter": 0, "name": "Table of Contents", "est_pages": 1, "type": "structural"},
    {"chapter": 1, "name": "...", "est_pages": 5, "type": "content"},
    {"chapter": 2, "name": "...", "est_pages": 8, "type": "content"},
    # ...
    {"chapter": 99, "name": "Disclaimer / Appendix", "est_pages": 1, "type": "structural"}
]
state["last_updated"] = datetime.now().isoformat()
```

Proceed to Step 3.
