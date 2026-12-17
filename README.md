# design-patterns-principles

Codex skill for language-agnostic software design and architecture reviews. It helps choose patterns and principles based on concrete design forces, with safeguards against overengineering and cargo-cult recommendations.

## Current version

`1.0.0` — see [CHANGELOG.md](CHANGELOG.md).

## Contents

- `SKILL.md`: workflow, decision rules, and response contract.
- `references/`: focused guidance for principles, GoF, domain, enterprise, distributed patterns, and pseudocode examples.
- `agents/openai.yaml`: skill interface metadata.

## Install

Clone the repository into the Codex skills directory:

```sh
git clone https://github.com/smaje99/design-patterns-principles.git ~/.codex/skills/design-patterns-principles
```

To update an existing clone:

```sh
git -C ~/.codex/skills/design-patterns-principles pull --ff-only
```

## Use

Invoke `$design-patterns-principles` to analyze design forces, compare patterns, or plan a focused refactor. The skill defaults to English and uses the relevant reference files as needed.

## Versioning

The Git tag is the release source of truth. Release notes are recorded in [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See [LICENSE](LICENSE).
