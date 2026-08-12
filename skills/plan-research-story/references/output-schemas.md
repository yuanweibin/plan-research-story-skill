# Output schemas

Use these as adaptable templates, not mandatory sections. Create files only when the user requests persistent artifacts. Follow the user's language and omit empty or low-value sections.

## `paper_plan/story_brief.md` — default persistent artifact

```markdown
# Paper story brief

## Provisional paper question

## Recommended story
- One-sentence thesis:
- Contribution type:
- Reader takeaway:
- Scope and boundary:
- Why this story matters:

## Alternative stories
### Option B — descriptive name
- Thesis:
- Advantage:
- Main risk:
- When to prefer it:

### Option C — fallback name
- Thesis:
- What remains publishable if the preferred story weakens:

## Literature position
- Closest-work clusters:
- Main overlap:
- Provisional novelty boundary:
- Terminology, benchmark, or baseline implications:
- Sources and access date:

## Venue ladder
| Position | Venue | Fit | Evidence expected | Main risk or upgrade |
|---|---|---|---|---|

Primary recommendation:

## Provisional Results and figures
| Section or figure | Question | Main message | Decisive comparison | Limitation or branch |
|---|---|---|---|---|

## Decision-changing gaps
1.
2.
3.
```

## `paper_plan/paper_outline.md`

```markdown
# Paper outline

## Working thesis and scope
- Thesis:
- Applies to:
- Does not claim:
- Intended audience and venue:

## Results architecture
### R1 — question-led title
- Question:
- Main message:
- Decisive comparison:
- Figure or table:
- Expected conclusion:
- Limitation or alternative branch:

## Figure plan
| Figure | Reader takeaway | Required result | Current status |
|---|---|---|---|

## Introduction logic
1. Why the problem matters
2. What current approaches can do
3. The precise unresolved gap
4. The study question and approach
5. Supported contributions

## Discussion logic
- Interpretation:
- Relation to closest work:
- Scope and failure boundaries:
- Scientific or practical implications:
- Future work that is not required for the current claim:
```

## `paper_plan/evidence_audit.md` — explicit Evidence audit only

```markdown
# Evidence audit

## Evidence ledger
| ID | Result or observation | Provenance | Source type | Source pointer | Conditions and caveat |
|---|---|---|---|---|---|

## Claim–evidence map
| Claim ID | Exact bounded claim | Level | Evidence IDs | Rival explanation | Missing decisive evidence |
|---|---|---|---|---|---|

## Claim-language corrections
| Current wording | Problem | Calibrated wording |
|---|---|---|

## Decision summary
- Claims supportable now:
- Claims requiring narrower wording:
- Claims not yet supportable:
```

## `paper_plan/experiment_plan.md` — explicit or living Experiment planning

When the user requests a detailed Results/experiment plan, asks to maintain one, or an existing plan is being updated from new project information, read [results-experiment-plan.md](results-experiment-plan.md) and use its detailed structure and update rules. The compact schema below is only for a narrowly scoped one-off experiment question.

```markdown
# Decisive experiment plan

## Story decision
- Preferred story:
- Main competing explanation:
- Result that would change the story:

## Active tests
### T1 — test name
- Claim decided:
- Competing explanations:
- Design and fair controls:
- Predefined success criterion:
- Meaning of null or opposite result:
- Dependencies and approximate burden:
- Expected artifact:
- Priority:
- Stop or pivot rule:

## Immediate next actions
1.
2.
3.

## Deferred work
| Experiment | Why it is not decision-critical now | Revisit when |
|---|---|---|
```

## File behavior

- Keep stable identifiers only in audit and experiment files; ordinary story coaching does not need IDs.
- Mark unverified citations `[citation to verify]`; never invent a reference.
- Link to exact artifacts only when artifact inspection was requested and sources are available.
- Update an existing file instead of creating dated duplicates. Add a short dated decision note only when a new result materially changes the story or venue.
- Keep primary data, manuscripts, and user-authored source files untouched unless the user explicitly requests edits.
