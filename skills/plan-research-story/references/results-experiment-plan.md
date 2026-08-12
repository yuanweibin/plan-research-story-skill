# Living Results and experiment plan

## Purpose

Create and maintain `paper_plan/experiment_plan.md` as the persistent decision document connecting the paper story to decisive experiments. Use detailed tables to make experimental groups, controls, data splits, metrics, success criteria, figures, priorities, and pivot rules explicit.

This is a blueprint, not fixed domain content. Adapt terminology, physics, metrics, baselines, and section count to the project. Never carry example-specific assumptions into another project.

## Table of contents

1. File lifecycle
2. Source-of-truth rules
3. Update procedure
4. Required plan structure
5. Table schemas
6. Cross-propagation rules
7. Output behavior

## 1. File lifecycle

- Create `paper_plan/experiment_plan.md` when the user requests a Results/experiment plan or asks to maintain one.
- If the file already exists, read it completely and update it in place whenever the user supplies, corrects, retracts, or constrains information relevant to the paper or experiments.
- Do not create `experiment_plan_v2.md`, dated duplicates, or a parallel plan unless the user explicitly asks for a snapshot.
- Keep primary data and manuscripts untouched.
- Use the user's language, retaining domain-standard English terms when translation would reduce precision.

## 2. Source-of-truth rules

Apply the following precedence within the same project:

1. newer explicit user correction or retraction;
2. inspected primary project artifact for artifact-backed facts;
3. earlier user-reported statement;
4. inference from the project account;
5. generic template assumption.

Do not let a template default overwrite project facts. When sources conflict and neither clearly overrides the other, mark the item `UNKNOWN` and preserve the conflict as a decision-changing gap.

Track status where it affects claims or experimental decisions:

| Status | Use in the plan |
|---|---|
| `OBSERVED` | Verified from a primary project artifact. |
| `REPORTED` | Stated by the researcher but not inspected. |
| `INFERRED` | Interpretation derived from the current account. |
| `PROPOSED` | Planned test, expected outcome, or desired capability. |
| `UNKNOWN` | Missing, ambiguous, or contradictory. |

## 3. Update procedure

For every relevant user update:

1. **Classify the update:** addition, correction, retraction, new result, null/negative result, new constraint, changed target venue, or terminology clarification.
2. **Locate affected claims:** identify which paper claim and competing explanation the update changes.
3. **Propagate the change:** revise all affected Results sections, tests, controls, splits, metrics, figures, priorities, success criteria, and pivot rules.
4. **Re-rank work:** promote experiments that now decide the story; defer experiments that no longer change a decision.
5. **Calibrate wording:** change claim status and scope. A new reported result remains `REPORTED` until inspected.
6. **Preserve identifiers:** keep IDs stable when scientific roles are unchanged. Mark retired tests as deferred or obsolete instead of deleting history when that history explains a major decision.
7. **Summarize the delta:** report what changed, why it matters, and the next one to three actions.

Add a dated decision note only when the preferred story, venue tier, or P0/P1 ordering materially changes:

```markdown
## Decision notes

- YYYY-MM-DD — New information: ... Consequence: ... Changed sections/tests: ...
```

## 4. Required plan structure

Use the following order, omitting only sections that genuinely cannot yet add value:

1. **Title, status, purpose, and current scope**
2. **Preferred story and competing explanations**
3. **Confirmed facts, working assumptions, and unresolved definitions**
4. **Results architecture**
5. **Data design, splits, and leakage controls**
6. **Detailed experiment plans for each Results section**
7. **Baselines, control groups, and ablations**
8. **Scaling, sample-efficiency, robustness, or generalization analysis when relevant**
9. **Statistical analysis and uncertainty**
10. **Figures, tables, and supplementary artifacts**
11. **Active-test priority and stop/pivot rules**
12. **Minimum reproducibility records**
13. **Claim-support thresholds and current status**
14. **Immediate next actions**
15. **Decision-changing unknowns or placeholders**
16. **Decision notes**, only after a material update

Organize Results by scientific questions or claims, never by chronological workflow or software modules. Each Results section must connect one question, one bounded claim, one decisive comparison, one main figure/table, and one weaker-result branch.

## 5. Table schemas

### A. Story decision

| Item | Current definition | Status or boundary |
|---|---|---|
| Preferred story | One-sentence argument | `INFERRED` until evidence supports it |
| Main method contribution | Specific non-obvious capability | Scope |
| Main empirical contribution | Strongest reported signal | `REPORTED`/`OBSERVED` |
| Competing explanation A | Strongest credible rival | Test that distinguishes it |
| Story-changing result | Result that would force a pivot | Pivot destination |

### B. Assumption and definition register

| ID | Item | Current definition | Status | Risk if wrong | Affected tests |
|---|---|---|---|---|---|

Include definitions that govern sample independence, train/validation/test roles, fidelity, intervention, autonomy, generalization, outcome direction, and resource limits.

### C. Results architecture

| Results ID | Scientific question | Bounded claim | Decisive comparison | Main artifact | Priority | Weaker-result branch |
|---|---|---|---|---|---|---|

Use `R1`, `R2`, and so on. Preserve IDs across updates when their scientific question is stable.

### D. Data design and leakage controls

| Split or cohort | Construction | Purpose | Discovery access | Model-selection access | Supported scope |
|---|---|---|---|---|---|

| Leakage check | Pass condition | Record |
|---|---|---|

Make the unit of analysis explicit. Do not treat correlated measurements, pixels, grid points, repeated time steps, or augmented copies as independent scientific samples unless the analysis justifies it.

### E. Detailed experiment matrix

| Test ID | Claim decided | Experiment and control | Fixed factors | Changed factor | Metric | Predefined success criterion | Null/opposite meaning | Output | Priority |
|---|---|---|---|---|---|---|---|---|---|

Every P0 test must distinguish the preferred explanation from a credible rival. Replace vague criteria such as “performs well” with a direction, comparison, interval, threshold, or model-selection rule that can be evaluated after the result arrives.

### F. Training or intervention groups

| Group ID | Procedure | Matched budget or exposure | Question answered | Required? |
|---|---|---|---|---|

Control sample count, information access, optimization steps, compute budget, model capacity, tuning budget, stopping rule, and evaluation split wherever they could explain the result.

### G. Generalization or condition matrix

| Model or method | IID | Shift A | Shift B | Combined shift | Repeats | Purpose |
|---|---:|---:|---:|---:|---:|---|

Name each tested shift. A random held-out split supports held-out performance, not broad generalization.

### H. Scaling or sample-efficiency analysis

| Item | Planned setting | Reason |
|---|---|---|

| Candidate relation | Mathematical form | Interpretation | Comparison rule |
|---|---|---|---|

Use nested datasets when possible, multiple independent seeds or resamples, reasonable competing functional forms, residual checks, and at least one held-out scale before calling an empirical relation a scaling law. If evidence is weaker, report a bounded trend or saturation behavior.

### I. Statistical analysis

| Item | Planned method | What it cannot establish |
|---|---|---|

Specify the independent unit, paired/unpaired structure, uncertainty interval, effect size, multiplicity rule, random-seed role, and treatment of failures. Training seeds do not replace independent scientific samples.

### J. Figure and table plan

| Figure or table | Reader takeaway | Panels or contents | Required tests | Weaker-result treatment |
|---|---|---|---|---|

### K. Active priority and pivot rules

| Order | Test ID | Claim decided | Minimum design | Advancement gate | Stop/pivot rule | Burden |
|---:|---|---|---|---|---|---|

Use `P0` only when the central story cannot be judged without the test, `P1` for scope/mechanism/practical elevation, and `P2` for robustness or completeness.

### L. Claim-support thresholds

| Planned claim | Minimum supporting evidence | Current status | Permitted wording now |
|---|---|---|---|

Apply the overclaim gates from `claim-evidence-rubric.md` to causality, mechanism, generalization, statistical significance, state of the art, novelty, autonomy, universality, and scope.

## 6. Cross-propagation rules

When one item changes, inspect at least these downstream effects:

| New information | Must reconsider |
|---|---|
| Sample count or split correction | Leakage, unit of analysis, uncertainty, sample-efficiency claim, all group descriptions |
| Method or equation definition correction | Contribution type, closest baselines, physical checks, ablations, terminology |
| New positive result | Claim status, effect size, cross-condition scope, figure placement, next decisive rival |
| Null or negative result | Preferred/fallback story ranking, stop rule, claim wording, venue tier, figure logic |
| New OOD condition | Generalization definition, split construction, required baselines, Results scope |
| New model architecture | Cross-architecture matrix, tuning fairness, compute burden, universality wording |
| New resource constraint | P0/P1 ranking, minimum viable matrix, deferred work |
| Changed target venue | Evidence expectations, external validation, figure count, practical/mechanistic emphasis |
| Human intervention disclosed | Autonomy wording, audit table, reproducibility records |

Do not update only the sentence that contains the corrected fact. A living plan is internally consistent only when all dependent tables change together.

## 7. Output behavior

After creating or updating the file, return:

- a clickable link to `paper_plan/experiment_plan.md`;
- the sections and stable IDs changed;
- the main consequence for the paper story or claim scope;
- the next one to three active actions.

Do not paste the entire plan into the response unless the user asks. If no material plan change follows from the new information, say so and explain which existing assumption or test already covers it.
