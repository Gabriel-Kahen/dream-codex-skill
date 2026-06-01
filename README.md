# Dream Codex Skill

Dream is a Codex skill for turning a rough direction into a small set of ambitious, testable ideas.

It asks Codex to slow down before answering: explore multiple framings, search for prior work when useful, run thought experiments, stress-test candidates, and then present the strongest ideas in readable briefs.

## Why it is useful

- Avoids first-pass, obvious brainstorming.
- Grounds creative ideas in prior art, constraints, and failure modes.
- Pushes ideas toward concrete first tests instead of vague concepts.
- Helps compare unusual research, product, software, experiment, or writing directions without exposing private scoring.

## Install

Clone this repository into your Codex skills directory:

```sh
mkdir -p ~/.codex/skills
git clone https://github.com/Gabriel-Kahen/dream-codex-skill.git ~/.codex/skills/dream
```

Then ask Codex to use Dream, for example:

```text
Use Dream to generate unusual, high-potential product ideas for local-first software.
```

## Contents

- `SKILL.md`: the Dream skill instructions.
- `agents/openai.yaml`: display metadata for OpenAI/Codex skill surfaces.

No license is specified yet.
