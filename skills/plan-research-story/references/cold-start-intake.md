# Cold-start intake

## Goal

Build enough shared understanding to propose a useful paper story without requiring a finished narrative, organized evidence, or uploaded files.

## Default behavior

Use the researcher's account as provisional input. Do not ask for files, paths, logs, data tables, or source artifacts unless the researcher explicitly requests evidence inspection. Do not delay synthesis until every unknown is answered.

Ask at most two questions in the first round, combining related points:

1. **Problem and work:** What is being studied, why does it matter, what was done, and what result or capability appears most important?
2. **Meaning and destination:** What seems new, what should the reader remember, who is the intended audience, and are there important constraints or a desired journal?

If the user already supplied enough information, skip the questions and draft the provisional story immediately.

## First useful response

Return a compact interpretation using only fields that add value:

- **Problem:** the concrete unresolved difficulty;
- **Paper question:** a question that can organize Results;
- **Approach:** what differs from current practice;
- **Current signal:** what the researcher reports appears to have happened;
- **Likely contribution:** method, empirical finding, mechanism, theory, resource, software, or application;
- **Reader takeaway:** the one idea worth remembering;
- **Provisional novelty:** how it may differ from the closest known work;
- **Story direction:** the recommended narrative and one alternative;
- **Venue direction:** likely audience and an initial current-fit/stretch/fallback ladder;
- **Decision-changing unknowns:** only the few unknowns that could change the story or venue.

Use natural language. Do not display provenance codes, claim IDs, or audit tables unless the user asks for evidence evaluation.

## Follow-up behavior

Ask only questions that materially change the recommended story, literature search, journal tier, or Results structure. Do not repeat an unanswered request. After each answer, revise the synthesis and advance to the next useful writing decision.

Examples of high-value follow-ups include:

- Which closest work is the intended comparison?
- Is the main contribution a method, scientific finding, software system, benchmark, or application?
- Which result most clearly separates the project from the strongest alternative?
- Does the intended audience care most about mechanism, performance, usability, or a reusable resource?
- What evidence is realistically available before submission?

Do not ask these automatically.

## Cold-start cases

### No experiments yet

Frame competing hypotheses, a plausible paper question, and a research-to-paper path. Do not write expected outcomes as results.

### Some reported results

Use them as working assumptions and produce a story. Qualify claims briefly where needed; do not demand verification.

### Many raw artifacts

Ignore them unless the user asks for inspection. If inspection is requested, switch to Evidence audit and inventory only decision-relevant artifacts.

### A desired story already exists

Treat it as one candidate. Offer at least one genuinely different framing and explain the tradeoff.

### A prestigious journal is requested

Give both the strongest story supportable now and the evidence or scope upgrade needed for the requested venue. Also provide a realistic current-fit and fallback option.
