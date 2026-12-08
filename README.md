# Blog-Occ

Evaluation benchmark for **fine-grained occupation inference** from long-form user-generated text.

The benchmark is built on the public [Blog Authorship Corpus](https://www.cs.bgu.ac.il/~yoavd/download.html) (Schler et al., 2006): 19,320 bloggers and roughly 681k posts with **12 coarse industry labels only**. We extend it with **120 O\*NET-SOC–aligned occupation classes** and fine-grained labels on an evaluation subset constructed under a single, fully specified protocol.

## Release scope (read this first)

**This repository is an annotation overlay, not a standalone text dataset.**

We release only the **user–label correspondence** for **2,583** Blog Authorship Corpus bloggers:

| What we provide | What we do **not** provide |
|-----------------|----------------------------|
| `user_id` → fine-grained occupation label mapping | Blog post text |
| Annotator votes and gold labels | Raw corpus files |
| Profile metadata and summary stats from the original corpus | A self-contained inference-ready text bundle |

To run models or reproduce evaluation, you **must**:

1. Obtain the original [Blog Authorship Corpus](https://www.cs.bgu.ac.il/~yoavd/download.html) under its license terms.
2. Join corpus posts to this release by **`user_id`**.
3. Use the joined `(user_id, posts)` pairs with labels from `evaluation_2583.jsonl` as evaluation instances.

Without the original corpus, this repository alone is **insufficient** for text-based occupation inference—it only defines *which users were labeled* and *what their labels are*.

---

## What is included

| File | Description |
|------|-------------|
| `evaluation_2583.jsonl` | **User–label correspondence** for 2,583 bloggers: `user_id`, profile fields, occupation labels, per-annotator votes, and summary stats. **No post text.** |
| `occupation_taxonomy_120.json` | 120-class occupation taxonomy (label definitions, coarse industry, per-class scope notes) |
| `README.md` | Dataset description and join instructions |

Each JSONL line is one labeled user. The join key is always **`user_id`**.

---

## How to use (required workflow)

```
Blog Authorship Corpus          This repository
(post text, by user_id)    +    (labels, by user_id)
         │                              │
         └──────── join on user_id ──────┘
                        │
                        ▼
              evaluation instances
         (text history + gold occupation)
```

**Step-by-step:**

1. **Download** the [Blog Authorship Corpus](https://www.cs.bgu.ac.il/~yoavd/download.html).
2. **Load** the 2,583 `user_id` values from `evaluation_2583.jsonl`.
3. **Extract** all posts for those IDs from the corpus.
4. **Sort** posts chronologically per user (matching our annotation protocol).
5. **Evaluate** your model on the joined text; compare predictions to `profile.occupation`.

We do not host or mirror post bodies here—to keep the release small and to respect the original corpus distribution terms.

---

## Construction pipeline

The pipeline matches the dataset description in our paper.

1. **Eligibility.** Bloggers with at least **30 posts** in the original corpus are retained (4,512 eligible profiles). No model is used to sample or rank users.

2. **Annotation.** Three annotators independently assign **one primary occupation** per blogger from the 120-class taxonomy after reading the full posting history. Scope notes for each class reduce boundary ambiguity. Labels refer to the **blogger’s own primary occupation**, not occupations of third parties mentioned in the text. **No model assigns gold labels.**

3. **Adjudication and consistency checks.** A user enters the evaluation set only if **at least two annotators agree** on the same fine-grained occupation. Users with three-way disagreement, insufficient occupational evidence, or unresolved multi-role ambiguity are excluded. We further enforce age-/profile-consistent constraints: ages 13–17 are not assigned credentialed adult careers, and profiles whose coarse industry is `Student` are not assigned incompatible adult professional labels; such cases are labeled `Undergraduate Student` (the student identity available in the 120-class taxonomy).

4. **Evaluation set.** The released file contains the **2,583** users that pass adjudication. On this set, **89.0%** of users have full three-way agreement; the remaining **11.0%** are retained under two-of-three majority agreement.

---

## Evaluation-set statistics

Computed from `evaluation_2583.jsonl` (label release):

| Metric | Value |
|--------|------:|
| Users | 2,583 |
| Mean posts per user | 138.0 |
| Median posts per user | 75 |
| Full three-way agreement | 89.0% |
| Majority-only (2/3) agreement | 11.0% |
| Users with occupational cue terms | 100.0% |
| Unique occupation labels (in eval) | 64 |
| Taxonomy size | 120 |

Top labels (count): Undergraduate Student (842), Police Officer (199), Executive (188), Secondary School Teacher (164), Waiter (153).

**Interpretation.** Results on this benchmark characterize fine-grained occupation inference when long-form text supports a majority-agreed, profile-consistent fine-grained label after adjudication—they are **not** representative of arbitrary social-media users without such evidence.

---

## Data format

### One user record (JSONL line)

```json
{
  "user_id": "3780951",
  "source": "blog_authorship_corpus",
  "profile": {
    "gender": "female",
    "age": 17,
    "industry_coarse": "Student",
    "industry_12": "Education",
    "occupation": "Undergraduate Student"
  },
  "annotation": {
    "occupation": "Undergraduate Student",
    "annotator_votes": [
      "Undergraduate Student",
      "Undergraduate Student",
      "Undergraduate Student"
    ]
  },
  "stats": {
    "post_count": 50,
    "word_count": 5961,
    "job_term_hits": 92,
    "job_term_ratio": 15.43
  },
  "occupation_id": 110,
  "occupation_coarse": "Education"
}
```

- **`user_id`**: **required join key** to Blog Authorship Corpus posts.
- **`profile.occupation`**: gold label (majority-agreed).
- **`annotation.annotator_votes`**: three annotator decisions.
- **`stats`**: corpus-derived summary statistics (no post text).
- **`occupation_id` / `occupation_coarse`**: links to `occupation_taxonomy_120.json`.

### Taxonomy entry

```json
{
  "id": 110,
  "label": "Undergraduate Student",
  "coarse": "Education",
  "scope": "Enrolled in undergraduate program; primary identity is student."
}
```

---

## Quick start

```python
import json

labels_by_user = {}
with open("evaluation_2583.jsonl", encoding="utf-8") as f:
    for line in f:
        user = json.loads(line)
        labels_by_user[user["user_id"]] = {
            "gold": user["profile"]["occupation"],
            "votes": user["annotation"]["annotator_votes"],
            "occupation_id": user["occupation_id"],
        }

# Join separately to Blog Authorship Corpus posts by user_id.
```

**`user_id` is the only link between this release and the corpus text.**

---

## License and use

- **Original Blog Authorship Corpus (required):** follow Schler et al. (2006) license terms. Post text must be obtained from the official corpus and joined via `user_id`; this repository provides labels only.
- **Ethics:** bloggers did not consent to modern LLM-based attribute inference. The corpus includes adolescent authors; use for **offline research evaluation only**, and do not deploy for high-stakes profiling or identification of real individuals.
