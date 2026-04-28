# Step 0: Content Input & Sufficiency Assessment

## Objective

Collect the user's report content and assess whether it is sufficient for generating
a high-density research/consulting deck with strict content fidelity.

---

## Prompt the User

Present content input options:

```
To create a research deck, I need your report content. Please provide one of:

1. Document file (doc/docx/md/txt) — best option for content control
2. PDF file — annual report, research report, etc.
3. Detailed prompt — at minimum, a structured outline with key data points

The more complete your input, the more strictly the deck will follow your content.
Sparse input increases the risk of AI-generated filler that may be inaccurate.
```

---

## Read Content

Based on file type:

| Format | Method |
|--------|--------|
| `.docx` / `.doc` | `python -m markitdown <file>` |
| `.md` / `.txt` | Direct file read |
| `.pdf` | `python -c "import pdfplumber; pdf=pdfplumber.open('<file>'); print('\\n'.join(p.extract_text() for p in pdf.pages if p.extract_text()))"` |
| Inline prompt | Use directly |

Store the extracted text for downstream steps. Count words and identify structure.

---

## Sufficiency Assessment

Evaluate content on three dimensions:

### 1. Volume
- Count total words (Chinese: count characters / 1.5 as rough word equivalent)
- Count distinct data points (numbers, percentages, statistics)
- Count tables / structured data

### 2. Structure
- Does the content have clear section headings?
- Are there logical divisions that map to deck chapters?
- Is there an executive summary or key findings section?

### 3. Data Density
- Are specific numbers, metrics, KPIs present?
- Are data sources cited?
- Are there enough quantitative claims for chart generation?

### Classification

| Level | Criteria | Action |
|-------|----------|--------|
| **HIGH** | >3000 words + structured sections + data points throughout | Proceed. Tell user: "Your content is comprehensive. The deck will strictly follow your provided material." |
| **MEDIUM** | 500-3000 words, or missing structure/data in some areas | Warn: "Your content covers the topic but has gaps in [specific areas]. The AI may need to supplement content in those sections, which risks inaccuracy. Would you like to: (a) provide additional content for those areas, or (b) proceed with the caveat that some content may be AI-generated?" |
| **LOW** | <500 words, or just a topic/title | Block: "This input is insufficient for a research-quality deck. Research decks require substantial, factual content to maintain accuracy. Please provide a more detailed report, structured outline with data, or specific source documents." |

---

## Ask for Output Directory

Ask the user where to save the output:
- Default: `~/Desktop/research-deck/`
- User can specify a different path

---

## Write State

After user confirms content sufficiency:

```python
import json, os
from datetime import datetime

state = {
    "version": "1.0",
    "current_step": "STEP_1_FORMAT",
    "steps_completed": ["STEP_0"],
    "output_dir": "<user_specified_or_default>",
    "content_source": "<file_path_or_'inline'>",
    "content_sufficiency": "<HIGH|MEDIUM>",
    "content_word_count": <count>,
    "language": None,
    "rendering_engine": None,
    "template_path": None,
    "color_scheme": {},
    "fonts": {},
    "outline": [],
    "storyline": [],
    "storyline_review": {"logic_passed": False, "fact_check_passed": False, "fact_check_results": []},
    "visuals": [],
    "chapters_rendered": [],
    "chapters_confirmed": [],
    "consistency_check_passed": False,
    "output_file": None,
    "last_updated": datetime.now().isoformat()
}

os.makedirs(state["output_dir"], exist_ok=True)
with open(os.path.join(state["output_dir"], "_deck_state.json"), "w") as f:
    json.dump(state, f, indent=2, ensure_ascii=False)
```

Proceed to Step 1.
