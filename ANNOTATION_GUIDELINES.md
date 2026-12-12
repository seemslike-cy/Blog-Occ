# Blog-Occ Annotation Guidelines

This document defines the decisions, specificity rules, and SOC coding conventions used to produce Blog-Occ reference labels. The guideline was frozen after a dual human pilot with third-annotator adjudication and is used for both human review and guideline-conditioned pool-wide annotation.

## Target

Assign the author’s **own main activity during the blog period**:
- if the author is in paid work, a resume-style description of the main job, only as specific as the text supports;
- otherwise, exactly one of the non-occupation statuses below.

Occupations of third parties (spouse, parents, friends, colleagues, celebrities, or fictional characters) are never valid labels.

## Decisions

Exactly one decision per blogger:

| Decision | Definition |
|----------|------------|
| `OCC` | The author does paid work and the text indicates what kind of work. |
| `OCC_UNSPEC` | The author is clearly employed, but the kind of work is never stated (or only a workplace or field is given). |
| `STUDENT` | The author’s main activity is study (secondary, undergraduate, graduate, or vocational). |
| `HOMEMAKER` | The author’s main activity is care of home and family, with no paid job. |
| `RETIRED` | The author is retired from a career. |
| `UNEMPLOYED` | The author is out of work and seeking employment. |
| `NILF` | Other non-labour-force status (e.g., long-term illness, travel, living off savings). |
| `INSUFF` | The dossier provides no usable evidence about work, study, or status. |
| `MULTI` | Two or more co-equal jobs are described and the text gives no basis for choosing a main occupation. |

## General rules

1. Use only evidence about the author. Quoted narratives, role-play, lyrics, quizzes, and third-party jobs are not evidence about the author.
2. Occupations are paid work. Hobbies, volunteering, schoolwork, and household chores are not occupations unless the text presents them as work done for pay.
3. Prefer the job held for most of the blog period, or for the most recent substantial portion of that period. Record secondary or former jobs in `other_work`.
4. If study is the main activity, choose `STUDENT` even when a part-time or seasonal job is mentioned; place that job in `other_work` and set `student_level`.
5. Be exact: do not upgrade underspecified roles (e.g., nurse’s aide is not a registered nurse) and do not strip stated specificity.
6. Use `OCC_UNSPEC` when employment is certain but the occupation is unknown; record a stated setting in `field` when available.
7. Use `MULTI` only for co-equal jobs. If one job is clearly primary, choose `OCC` and record the others in `other_work`.
8. Set `confidence` to `high` for an explicit author statement, `medium` for several consistent clues, and `low` for an indirect best estimate.
9. Set `timing` to `current`, `former`, `mixed`, or `unclear` relative to the blog period.

## Evidence dossiers

Each blogger is annotated from an evidence dossier drawn from the full posting history: first-person role statements, work-related sentences, occupation mentions, life-context sentences, the opening post, and evenly spaced excerpts. Short blogs are included in full. Evidence is cited by dossier sentence identifiers and checked programmatically against the dossier text.

## SOC coding

Occupation descriptions are mapped to the 2018 U.S. Standard Occupational Classification.

1. The label space comprises the 867 SOC detailed occupations (`xx-xxxx`). O\*NET data-level extensions (`.01`–`.08`) are not used.
2. Set `granularity` to the finest SOC level uniquely supported by the description: `detailed`, `broad`, `minor`, or `major`.
3. Code the work performed, not educational credentials or job-title prestige alone.
4. Store official ancestors in `broad_code`, `minor_code`, and `major_code`. For coarser labels, use the ancestor specified by `granularity` as the reference label; the stored `soc_code` is not a detailed reference label.

Blog-Occ-FG contains only records with `granularity = detailed` and a non-null `soc_code`.

## Consistency constraints

After coding:
- bloggers aged 13–17, or whose corpus industry field is `Student`, must not retain credentialed adult SOC codes (management; business and financial operations; computer and mathematical; architecture and engineering; life, physical, and social science; community and social service; legal; healthcare practitioners; and credentialed educational instruction and library or protective-service occupations);
- such cases are relabeled `STUDENT`, occupation codes are cleared, and `constraint` is set to `age_minor` or `industry_student`.

Constraint cases are included in human review.

## Human verification

| Stage | Sample | Procedure |
|------:|--------|-----------|
| Guideline pilot | Stratified subset of the eligible pool | Dual independent human annotation; third annotator resolves disagreements; guideline frozen |
| Fine-grained confirmation | All detailed-SOC candidates | Dual human review of assisted occupation labels, SOC code, granularity, and timing; third annotator adjudicates disagreements |
| Missed-occupation audit | Stratified non-detailed sample | Check for occupations that should have received a detailed code |
| Independent audit | Sample of the evaluation set | Blind review of evidence support and granularity |

Human reviewers do not observe downstream inference-system predictions during verification.
