# Blog-Occ

Blog-Occ is a benchmark for fine-grained occupation inference from long-form user-generated text. It extends the Blog Authorship Corpus (Schler et al., 2006) with reference occupation labels based on the 2018 U.S. Standard Occupational Classification (SOC) for every blogger in a fixed eligible pool: all 4,512 bloggers with at least 30 posts. No model-based sampling or ranking is used to define eligibility.

This release is an **annotation overlay**. It provides user–label correspondences and the SOC taxonomy. It does not redistribute blog post text. Users must obtain the original corpus under its license and join records on `uid` (the corpus user identifier).

## Release layout

| Path | Description |
|------|-------------|
| `Blog-Occ-Full/evaluation_full.jsonl` | Labels for all 4,512 eligible bloggers |
| `Blog-Occ-FG/evaluation_finegrained.jsonl` | Fine-grained evaluation subset: 814 bloggers with a SOC detailed-occupation code (198 distinct codes) |
| `occupation_taxonomy_soc2018.json` | SOC 2018 hierarchy (major, minor, and broad groups), observed SOC codes, and class counts |
| `ANNOTATION_GUIDELINES.md` | Annotation decisions, specificity rules, and SOC coding rules |
| `DATASET_STATISTICS.json` | Summary statistics for Full and FG |
| `MANIFEST.json` | File sizes, row counts, and checksums |

Blog-Occ-FG is a deterministic subset of Blog-Occ-Full: every `uid` in FG appears in Full with identical field values.

## Label schema

Each JSONL line is one blogger.

- `decision`: `OCC`, `OCC_UNSPEC`, `STUDENT`, `HOMEMAKER`, `RETIRED`, `UNEMPLOYED`, `NILF`, `INSUFF`, or `MULTI`
- For occupations: `occupation` (resume-style description); `soc_code`, `soc_title`; `granularity` ∈ {`detailed`, `broad`, `minor`, `major`}; ancestor codes `broad_code`, `minor_code`, `major_code`
- `confidence`: `high` | `medium` | `low`
- `timing`: `current` | `former` | `mixed` | `unclear`
- `student_level` (when `decision` = `STUDENT`): `secondary` | `undergraduate` | `graduate` | `vocational` | `unknown`
- `constraint`: `age_minor` or `industry_student` when a credentialed occupation was downgraded under the consistency rules; otherwise null

For coarser annotations, the reference label is the corresponding `broad_code`, `minor_code`, or `major_code`, as specified by `granularity`; the stored `soc_code` is not a detailed reference label in these cases.

Blog-Occ-FG contains all rows with `granularity = detailed` and a non-null `soc_code` (814 users, 198 distinct SOC detailed codes). This fine-grained subset is the primary evaluation set used in the paper.

## Annotation

Labels are produced by a human-guided, LLM-assisted protocol:

1. **Eligibility.** Retain bloggers with at least 30 posts (4,512 users).
2. **Guideline development.** A stratified pilot is dual-annotated by human annotators; disagreements are resolved by a third annotator. The frozen guideline is `ANNOTATION_GUIDELINES.md`.
3. **Assisted annotation.** Evidence dossiers are constructed from each blogger’s posting history. **GLM-5.3**, prompted with the annotation guidelines and distinct from the evaluated inference backbones, assigns a decision and, where applicable, a resume-style occupation description with sentence-level evidence citations. Occupations are mapped to SOC 2018 (SOC candidate retrieval and code assignment; O\*NET `.01`–`.08` extensions are not used). Labels are only as fine-grained as the text supports.
4. **Human verification of fine-grained labels.** All detailed-SOC candidates undergo dual human review of the occupation description, SOC code, granularity, and timing; remaining disagreements are adjudicated. A stratified audit of 200 non-detailed records found 11 missed detailed occupations (5.5%), which were promoted after the same verification. Reviewers verify and revise the assisted labels without access to downstream model predictions.
5. **Consistency constraints.** Bloggers aged 13–17, or whose corpus industry field is `Student`, are not assigned credentialed adult SOC codes; such cases are labeled `STUDENT` with a `constraint` flag.
6. **Independent audit.** An independent audit examines evidence support and granularity appropriateness on a sample of the evaluation set.

Reference labels are inferred from public blog text. They are not independently verified employment records. Do not link `uid` values to external identity data or use the resource to target individuals.

## Joining the corpus

```python
import pandas as pd

fg = pd.read_json("Blog-Occ-FG/evaluation_finegrained.jsonl", lines=True).set_index("uid")
full = pd.read_json("Blog-Occ-Full/evaluation_full.jsonl", lines=True).set_index("uid")
# Parse blogs/<uid>.<gender>.<age>.<industry>.<sign>.xml from the Blog Authorship Corpus
# and join on uid.
```

## Dataset statistics

| | Blog-Occ-Full | Blog-Occ-FG |
|--|-------------:|------------:|
| Users | 4,512 | 814 |
| Mean / median posts | 119.8 / 62 | 143.4 / 75.5 |
| Distinct reference labels at the detailed level | 198 | 198 |
| Top-20 class share (FG) | — | 45.7% |

Full dataset summary: STUDENT 1,990; SOC-labeled 1,202; OCC_UNSPEC 798; INSUFF 357; other statuses 165. The decision breakdown and annotation reliability statistics are in `DATASET_STATISTICS.json`.
