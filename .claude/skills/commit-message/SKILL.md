---
name: commit-message
description: Use whenever suggesting or drafting a git commit message in this repo — staging changes, preparing a commit, or the user asks "what commit message" / "sugira uma mensagem de commit". Applies this project's Conventional Commits standard.
---

# Commit Message Standard

This repo enforces [Conventional Commits](https://www.conventionalcommits.org/) via Husky + commitlint (`.husky/commit-msg`, `commitlint.config.js`). Full rationale: [docs/technical/git-workflow.md](../../../docs/technical/git-workflow.md).

## Format

```
<type>(scope opcional): <descrição curta em português>
```

## Types → semver impact

| Type | When | Version bump |
|---|---|---|
| `feat` | new feature | minor |
| `fix` | bug fix | patch |
| `perf` | performance improvement | patch |
| `docs` | documentation only | none |
| `chore` | config, deps, maintenance | none |
| `refactor` | code change, no behavior change | none |
| `test` | adding/adjusting tests | none |
| `style` | formatting only | none |
| footer `BREAKING CHANGE:` | breaking change | major |

## Output rule

When suggesting a commit message to the user: give **only the single title line**, nothing else. No body paragraph, no bullet list explaining the change, no footer — the user reviews the diff themselves and only wants the short title to use. Never expand it into a multi-line message unless the user explicitly asks for a body.

Example of correct output:
```
chore: adiciona husky e commitlint para padronizar commits
```

Not this:
```
chore: adiciona husky e commitlint para padronizar commits

Configura hooks de commit-msg para validar mensagens seguindo
Conventional Commits, permitindo versionamento automático via
standard-version.
```
