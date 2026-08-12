# Claim–evidence rubric

Use this rubric for explicit Evidence audit, detailed Experiment planning, or high-stakes claim-language review. Do not expose the full rubric in ordinary story coaching.

## Provenance statuses

| Status | Meaning | Permitted use |
|---|---|---|
| `OBSERVED` | Verified in a primary artifact | May directly support a claim within the artifact's scope |
| `REPORTED` | Stated by the researcher, not inspected | Use provisionally and request verification when decision-critical |
| `INFERRED` | Interpretation derived from evidence | Present with reasoning and alternatives |
| `PROPOSED` | Planned work, desired outcome, or hypothesis | Never write as a result |
| `UNKNOWN` | Missing, ambiguous, or contradictory | Preserve explicitly |

Track provenance status separately from source type:

- `PROJECT_ARTIFACT`: data, figures, logs, protocols, or other materials produced by the project;
- `LITERATURE`: an external publication or public benchmark;
- `USER_ACCOUNT`: information stated by the researcher;
- `INFERENCE`: synthesis across sources.

For literature, the directly supportable observation is that the source reports a claim. Do not convert a published claim into verified project evidence or unquestioned ground truth.

## Claim support levels

| Level | Interpretation | Default language |
|---|---|---|
| `L0 Unsupported` | No relevant evidence or only expectation | hypothesize, ask whether, propose |
| `L1 Preliminary` | A signal exists but key controls, repetition, or provenance are missing | suggests, preliminary evidence |
| `L2 Supported` | Direct evidence and essential fair comparisons support the bounded claim | supports, demonstrates within the tested setting |
| `L3 Robust` | Repetition, uncertainty, sensitivity, and major alternatives are addressed | robustly supports, consistently demonstrates |
| `L4 Extended` | Meaningful external, cross-condition, mechanistic, or prospective validation supports broader scope | generalizes across the tested..., identifies a mechanism if causal criteria are met |

Do not treat the levels as a universal publication score. Apply domain norms and explain unusual evidence requirements.

## Contribution types

Classify novelty separately for each type:

- **Methodological:** a new procedure, representation, estimator, model, or workflow.
- **Empirical:** a previously undocumented or more precisely measured phenomenon.
- **Mechanistic:** evidence discriminating why or through what process an effect occurs.
- **Theoretical:** a new formal result, prediction, bound, or explanatory framework.
- **Resource:** a dataset, benchmark, instrument, software system, or protocol with demonstrated utility.
- **Application:** a meaningful capability or decision improvement in a real use setting.

Do not call integration of known components novel without identifying a non-obvious interaction, capability, or result.

## Overclaim gates

### Causality

Require an intervention, randomized or controlled design, natural experiment, valid identification strategy, or unusually strong mechanistic triangulation. Otherwise use association or compatibility language.

### Mechanism

Require a test that distinguishes the proposed mechanism from at least one plausible alternative. A visualization or correlation alone is not a mechanism demonstration.

### Generalization

Name the tested shift: unseen family, site, condition, time, population, regime, or task. Random train/test splitting usually supports held-out performance, not broad generalization.

### Statistical significance

Specify the test or interval, unit of analysis, repeated measures, multiplicity handling when relevant, and effect size. Do not substitute repeated training seeds for independent scientific samples.

### State of the art

Require current and relevant competitors, fair tuning and information budgets, common data and metrics, and clear exclusions. Prefer `outperforms the evaluated baselines` when coverage is incomplete.

### Novelty

Compare the contribution with the closest prior work, including independently rediscovered or differently named ideas. Mark novelty `UNKNOWN` until the search is adequate.

### Autonomy

Audit consequential human choices in data selection, prompts, candidate selection, evaluation, and reporting. Describe the workflow rather than using `autonomous` when humans remain in the loop.

### Universality and scope

State the parameter range, population, regime, or assumptions. Convert failure boundaries into a result when they are reproducible and informative.

## Decisive-test rubric

A high-value proposed test should:

1. distinguish the preferred claim from a credible rival;
2. change the paper story or an important decision under plausible outcomes;
3. have a success criterion specified before results are inspected;
4. produce an interpretable null or negative outcome;
5. fit the available resource envelope better than broad exploratory additions.

Reject or defer a test when it adds another dataset, model, metric, or parameter sweep without changing the credibility or scope of a central claim.

## Priority rubric

- `P0`: The central story cannot be judged responsibly without this evidence.
- `P1`: The evidence could elevate the paper from performance to mechanism, scope, or practical relevance.
- `P2`: The evidence improves robustness or completeness but is unlikely to change the story.

Do not label every reviewer-imaginable experiment `P0`. Rank active tests within each priority and identify the immediate next one to three actions.
