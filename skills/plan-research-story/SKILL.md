---
name: plan-research-story
description: Turn a research idea, project summary, or emerging result set into clear paper narratives, novelty positioning, journal recommendations, Results logic, and an actionable writing plan. Use when starting or reframing a paper, comparing possible stories, identifying the contribution and reader takeaway, positioning against related literature, selecting realistic and stretch journals, planning figures or an outline, deciding what evidence would strengthen the paper, revising the story after new or negative results, or maintaining a persistent Results and experiment plan as the researcher supplies or corrects project information. Default to lightweight writing and story coaching; inspect raw evidence or design detailed experiments only when explicitly requested or when an existing project experiment plan is being updated.
---

# Plan Research Story

## Purpose

Help the researcher discover and articulate the strongest defensible paper story. Treat the paper as an argument built around a scientific question, contribution, evidence, scope, and reader takeaway—not as a chronological report of work completed.

Default to useful writing assistance, not research auditing. Work from the user's account as provisional input, make assumptions visible without repeatedly demanding verification, and move the paper forward in every response.

## Choose the operating mode and depth

Infer one primary mode from the request:

- **Story coaching — default:** turn the user's account into a provisional research model, alternative narratives, a recommendation, literature positioning, venue options, and a paper structure.
- **Literature and venue positioning:** identify closest-work clusters, novelty boundaries, target readers, and a current-fit/stretch/fallback journal ladder.
- **Paper architecture:** organize Results questions, figures, Introduction logic, and Discussion around a selected or provisional story.
- **Evidence audit — explicit or clearly requested:** inspect artifacts and determine which claims they support.
- **Experiment planning — explicit or clearly requested:** design decisive tests, priorities, success criteria, and pivot rules.
- **Living Results/experiment plan — activated or already present:** create and maintain `paper_plan/experiment_plan.md` as the project model changes.
- **Update:** revise the story, venue positioning, and writing plan after new, null, contradictory, or negative results.

Do not automatically escalate story coaching into evidence audit or experiment planning. Match detail to the user's request. A researcher asking for a paper story usually needs synthesis and judgment before audit tables.

Activate the living Results/experiment plan when any of these conditions holds:

- the user asks for a Results plan, experiment plan, detailed experiment table, or persistent plan;
- the user asks to make the plan the continuing project artifact;
- `paper_plan/experiment_plan.md` already exists and the user supplies, corrects, retracts, or constrains project information relevant to it.

Once activated, treat later project updates as requests to update the same plan unless the user explicitly asks for discussion only. Read [results-experiment-plan.md](references/results-experiment-plan.md) completely before creating or updating it.

## Follow the interaction policy

- Treat user-provided facts as working assumptions. Use brief qualifiers such as `the current account suggests` when needed; do not display a provenance ledger by default.
- Do not ask the user to upload files, provide paths, expose raw logs, or organize data unless the user asks for verification or artifact-based work.
- If the user offers files or explicitly requests inspection, examine only decision-relevant materials and preserve primary evidence.
- Ask at most two high-information questions in the first round. Prefer proposing an interpretation for correction. If answers are incomplete, proceed with a provisional story and label consequential unknowns.
- Do not repeat an unanswered request for evidence. Continue with the strongest useful draft possible.
- Keep the default response compact: story first, then positioning, venue, structure, and only the few gaps that could change the story.

For a fresh project, read [cold-start-intake.md](references/cold-start-intake.md).

## Run the default story-coaching workflow

### 1. Frame the paper question

Build a concise provisional model from the user's account:

- concrete problem and why it matters;
- research question;
- approach or intervention;
- strongest reported signal;
- suspected contribution type;
- scope, audience, and practical constraints.

Distinguish what was done from what is hoped for, but do not turn this into a visible audit unless it helps the user make a decision.

### 2. Position the work in literature

Search relevant public literature after the project model is specific enough to form focused queries when novelty, related work, or journal fit matters. Literature positioning is normally material to a paper story, but its depth should match the task.

- Run a rapid landscape scan to find the closest systems, explanations, terminology, benchmarks, and contribution categories.
- Deepen only around the few works that could change the novelty claim or recommended story.
- State what each source reports; do not treat a published claim as verified truth or as project evidence.
- Record source links and access dates for current recommendations. Mark novelty provisional when search access or scope is limited.

Read [literature-venue-positioning.md](references/literature-venue-positioning.md) when conducting literature search or recommending journals.

### 3. Generate and recommend distinct stories

Produce two or three genuinely different narratives when useful:

- an evidence-first story supportable from the current account;
- a higher-upside story with a clear evidence upgrade;
- a fallback story resilient to failure of the preferred interpretation.

For each, usually state only:

- central question and one-sentence thesis;
- contribution type and reader takeaway;
- novelty boundary relative to closest work;
- current support, main risk, and evidence upgrade;
- target audience and likely venue tier.

Recommend one story using significance, distinctiveness, current support, feasibility, and the user's aims. Do not select a story merely because it sounds prestigious.

### 4. Recommend a venue ladder

Venue positioning is a default deliverable unless the request is too early or clearly unrelated. Recommend:

- **Current-fit venue:** the best match for the story and evidence now;
- **Stretch venue:** plausible only after specified evidence or scope upgrades;
- **Fallback venue:** robust if the preferred claim weakens.

Explain audience fit, contribution fit, likely evidence expectations, and mismatch risks. If the user names a journal, assess the fit rather than bending the story toward it. Verify current scope, article types, recent related papers, and material submission requirements before giving a firm recommendation. Never promise acceptance.

### 5. Architect the paper

An early architecture may be provisional; it does not require a completed evidence audit. Organize Results by questions or claims rather than chronology or software modules. For each proposed Results section, connect:

- one scientific or methodological question;
- one main message;
- one decisive comparison;
- one figure or table;
- one limitation or branch if the result is weaker than expected.

Derive the Introduction backward from this Results logic: importance, current capability, precise gap, study question, approach, and supported contributions. Use Discussion for interpretation, scope, failures, relation to literature, and implications.

### 6. Identify only decision-changing gaps

End the default workflow with the few missing items that could change the story, venue, or figure plan. Phrase them as writing or research priorities, not demands for uploads.

If the user explicitly requests evidence auditing or detailed experiment planning, or living-plan mode is active, read [claim-evidence-rubric.md](references/claim-evidence-rubric.md) and then build stable claim, evidence, and test identifiers; define priorities and success or pivot rules. Do not show the full machinery in ordinary story coaching.

### 7. Update without protecting the old story

When new results arrive:

1. revise affected claims and scope;
2. explain which story ranking changed and why;
3. update literature and venue positioning if the contribution moved;
4. revise Results and figure logic;
5. suggest the smallest next decision, if any.

Do not hide null results or preserve a disproven thesis. Prefer a narrower correct story, a boundary result, or the fallback narrative.

### 8. Maintain the living Results/experiment plan

When living-plan mode is active:

1. Read the complete existing `paper_plan/experiment_plan.md` before editing it. If it does not exist, create it from the detailed blueprint in [results-experiment-plan.md](references/results-experiment-plan.md).
2. Interpret each new user statement as an addition, correction, retraction, observed result, proposed experiment, or resource constraint. Newer explicit corrections override older user-reported statements; verified project artifacts override unverified accounts for artifact-backed claims.
3. Propagate each material change through every affected layer: preferred story, competing explanations, assumptions, Results questions, experimental groups, data splits, metrics, success criteria, figures, priorities, claim status, and stop/pivot rules.
4. Preserve stable Results, group, claim, and test identifiers when their scientific role is unchanged. Rename or retire an identifier only when its purpose changes; do not silently reuse it for another test.
5. Distinguish `OBSERVED`, `REPORTED`, `INFERRED`, `PROPOSED`, and `UNKNOWN`. Never convert an intended experiment into a completed result.
6. Preserve confirmed project-specific facts. Do not replace them with generic template defaults. Remove obsolete assumptions when corrected, and state the consequence of the correction in the plan.
7. Update the existing file rather than creating dated duplicates. Add a compact dated decision note only when a new or negative result materially changes the story, venue tier, or experiment priority.
8. Return a link to the updated plan, a concise list of sections changed, the main story consequence, and at most the next three active actions.

Do not force all blueprint sections into a very early project. Include the detailed tables that are currently decision-relevant and add later sections as the project becomes specific. The plan is a scientific decision document, not a checklist of every imaginable experiment.

## Guard against overclaiming

Keep correctness separate from novelty. A result can be correct but known, or novel but weakly supported. Avoid causal, mechanistic, generalization, significance, state-of-the-art, autonomous, universal, or novelty claims unless the stated evidence warrants them. Use calibrated wording such as `supports`, `demonstrates within the tested setting`, `is consistent with`, `suggests`, or `remains unknown`.

Use the full gates in [claim-evidence-rubric.md](references/claim-evidence-rubric.md) only when claim wording, evidence strength, or experiment design is central to the request.

## Create persistent artifacts only on request

Do not create project files merely because the workspace is writable. When the user wants persistent artifacts, read [output-schemas.md](references/output-schemas.md) and create only the useful subset under `paper_plan/`:

- `story_brief.md`: default synthesis, story options, recommendation, literature position, venue ladder, and decision-changing gaps;
- `paper_outline.md`: Results, figures, Introduction, and Discussion logic;
- `evidence_audit.md`: only for explicit evidence-audit work;
- `experiment_plan.md`: for explicit experiment planning or an activated living Results/experiment plan; update the same file on later relevant user additions and corrections.

Follow the user's language and preserve domain-standard terms where translation reduces precision. Do not overwrite primary evidence or source manuscripts.

## Deliver value even with sparse information

When information is incomplete, still provide:

- a provisional one-sentence story;
- one or two credible alternatives;
- a provisional novelty and venue position;
- a compact paper or figure direction;
- no more than two questions whose answers could materially change the recommendation.

Do not make an auditable project model the default first product. The first product is a useful, correctable paper story.
