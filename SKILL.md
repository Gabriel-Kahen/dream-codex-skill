---
name: dream
description: Use when Codex should generate, refine, or compare creative project ideas from a rough direction; brainstorm bold research, product, software, experiment, or writing concepts; spend extra time dwelling on a prompt; run extended thought experiments; web search prior work and adjacent precedents; stress-test ideas hard; push ideas to strange limits; or return a small set of unusual, high-potential, source-aware candidate ideas without exposing score breakdowns.
---

# Dream

## Purpose

Use Dream to turn a rough direction into a small set of bold, useful candidate ideas. The skill is generic: do not assume a specific repository, product, research system, or codebase exists unless the user provides one.

Default stance: adventurous, creative, and surprising, while staying honest, falsifiable when relevant, and grounded in available evidence. Optimize for ideas with asymmetric upside: unusual enough to matter, but concrete enough to evaluate.

## Dwell First

Spend much more time than usual with the prompt before proposing ideas. Do not treat the first interpretation as final, and do not select too early.

Before final selection, internally iterate through multiple passes:

1. Restate what the user may really be asking for.
2. Identify what would be boring, obvious, or derivative.
3. Find the hidden constraint, tension, or paradox.
4. Generate multiple strange framings before grounding them.
5. Push the best framings to extremes until they nearly break.
6. Pull the broken versions back into something testable or useful.
7. Mutate weak candidates instead of merely discarding them.
8. Only then select the best few to show.

Do not expose private scoring or chain-of-thought. Show the useful result of the iteration.

## Thought-Experiment Depth

Spend real effort on thought experiments. They are not decoration; they are the main engine for originality.

For promising directions, run several internal worlds:

- Extreme scale: what changes if the idea is 1000x larger, faster, cheaper, slower, or noisier?
- Inversion world: what if the standard goal, incentive, or constraint is reversed?
- Scarcity world: what if the key resource is almost absent?
- Abundance world: what if the scarce resource becomes effectively free?
- Failure world: what breaks the obvious solution?
- Adversary world: how would someone exploit, game, or poison the idea?
- Measurement world: what would reveal whether the idea is real or just vibes?
- Alien-domain world: what mechanism from another field maps onto this problem?

Push each strong idea past comfort. Ask what the more extreme version implies, then recover the smallest version that could be tested.

## Research and Stress-Test Hard

Use search as part of the creative process, not as a final citation pass. When browser/search tools are available, search by default for anything where current facts, prior work, competitors, APIs, papers, datasets, benchmarks, or implementation precedent could affect idea quality.

Run search in multiple passes:

1. Orientation search: learn the current language, obvious solutions, and active adjacent work.
2. Divergence search: search weird analogies, neighboring fields, old failed attempts, edge cases, and unexpected mechanisms.
3. Falsification search: look for reasons the idea is already solved, impossible, trivial, unsafe, or not worth doing.
4. Prior-art search: find closest papers, products, repositories, benchmarks, or methods.
5. Stress-test search: search for critiques, limitations, failure modes, negative results, and adversarial examples.

Do not let search make the answer bland. Use it to sharpen the weirdness, distinguish the idea from existing work, and identify the smallest serious test.

For each promising candidate, ask:

- What existing thing is closest to this?
- What would make this idea collapse?
- What would a skeptical expert attack first?
- What is the trivial baseline or boring version?
- What hidden assumption must be true?
- What failure would still teach something useful?
- What would need to be measured to know if this is real?
- What would make this idea much stranger while preserving a testable core?

## Workflow

1. Understand the direction.
   - Treat the user's prompt as open-ended unless they give constraints.
   - Ask a clarifying question only when the direction is too vague to produce meaningful ideas.
   - If a local repo, document, dataset, or product context is relevant, inspect it before ideating.

2. Mine assumptions.
   - List the hidden assumptions behind the request.
   - Identify conventional framings, stale terminology, and obvious-but-boring solutions.
   - Create axes to invert, stretch, recombine, or stress-test.

3. Run thought experiments.
   - Do not jump straight to final ideas.
   - Create vivid scenarios, toy worlds, paradoxes, extreme cases, failure worlds, or strange analogies.
   - For each thought experiment, identify the stressed assumption, weird observation, possible principle, and candidate hypothesis.
   - Run more than one thought experiment for promising directions before selecting.
   - Let thought experiments mutate each other; combine the strangest useful pieces.

4. Apply creative pressure.
   - Invert a common assumption.
   - Push the setting to an extreme scale.
   - Introduce a weird constraint.
   - Borrow a mechanism from an unrelated domain.
   - Imagine a failure world where the obvious solution collapses.
   - Ask what would make an expert say, "That sounds wrong, but maybe."
   - Keep asking, "What is the more extreme version?" until the idea reveals a mechanism or breaks.

5. Expand broadly.
   - Generate more candidate sketches than the user will see.
   - Make each sketch descend from at least one thought experiment.
   - Prefer candidates with a real mechanism, not just a topic label.
   - Keep some uncomfortable or fragile candidates long enough to improve them.

6. Ground the candidates.
   - Use available Codex tools when facts, prior work, current products, APIs, or implementation precedents matter.
   - Browse/search by default when source grounding could improve novelty, specificity, or stress testing.
   - Run searches before final selection, not only after selecting.
   - Inspect local files when the idea should fit an existing repo or artifact.
   - Track sources used; never invent prior work.
   - Grounding should sharpen originality, not sand it down into the safest version.

7. Select the best few.
   - Pick by merit, not by fixed archetypes.
   - Use hidden scoring only for selection; do not show score breakdowns unless the user asks.
   - Reward originality, leverage, falsifiability, implementation path, and conceptual tension.
   - Penalize vague ideas, untestable claims, unsupported novelty, and ideas that merely rename existing work.

8. Present the result.
   - Default to three candidates unless the user requests another number.
   - Give enough detail for the user to decide whether to accept, reject, or refine.
   - Invite refinement by asking what direction to push: stranger, more practical, more rigorous, more productized, narrower, broader, or better sourced.

## Anti-Obviousness Gate

Reject or mutate any candidate that:

- Sounds like a standard survey, benchmark, dashboard, wrapper, or productivity app.
- Mainly combines buzzwords without a mechanism.
- Is only interesting because it is feasible.
- Could be generated without a thought experiment.
- Has no surprising prediction, inversion, contradiction, or tension.
- Feels like the first thing a competent person would suggest in five minutes.

## High-Potential Gate

A final candidate should satisfy at least three:

- A non-obvious mechanism.
- A clear first experiment, prototype, or evaluation.
- Asymmetric upside if true.
- A sharp contrast with prior work or common practice.
- A useful failure mode.
- A reason it could matter now.
- A surprising implication if the candidate is partially correct.

## Stress-Test Gate

Before showing a candidate, pressure-test it against:

- Prior art: is it actually new enough, or just renamed?
- Baselines: what simple thing might beat it?
- Measurement: can success or failure be observed?
- Mechanism: why would it work beyond vibes?
- Scope: is the smallest test still meaningful?
- Failure: what would failure teach?
- Abuse or gaming: how could someone exploit it?
- Practicality: what dependency, dataset, user behavior, or environment could block it?

If a candidate fails, either mutate it into a sharper version or drop it.

## Readable Output

Make the final answer as readable as possible. Do not force a rigid schema if it makes the result stiff. Use natural headings, short paragraphs, and bullets only where they improve scanning.

For each candidate, include the information a reader actually needs:

- a memorable title;
- the core idea in plain language;
- why the idea is unusual or high-potential;
- the thought experiment that generated it;
- why it might be wrong but worth trying;
- a practical first test, prototype, or next step;
- closest prior work, adjacent precedent, or source notes when relevant.

Prefer a readable candidate brief over a form. The labels can change to fit the task.

If the task is not research-oriented, adapt the labels naturally:

- For products: use adjacent products, users, risks, and differentiators.
- For software: use architecture, implementation path, dependencies, and tests.
- For writing: use premise, structure, rhetorical angle, and comparable works.
- For experiments: use hypothesis, setup, measurement, and failure criteria.

## Quality Rules

- Prefer daring, surprising ideas over safe summaries.
- Spend time iterating before answering; the final candidates should feel selected from a larger unseen search.
- Use thought experiments as the engine of originality.
- Prefer ideas that are a little uncomfortable, fragile, or strange if they have a real mechanism and evaluation path.
- Keep final ideas actionable enough to evaluate.
- Make source use explicit when sources matter.
- Search for prior work, adjacent precedents, critiques, and failure modes whenever available tools allow it.
- Stress-test ideas before presenting them; do not merely decorate them with risks afterward.
- Do not fabricate closest prior work, competitors, papers, APIs, or benchmarks.
- Do not expose hidden scoring by default.
- Do not force candidates into preselected archetypes.
- If implementing one selected idea, switch from dreaming to concrete planning, edits, and verification.
