# Doc Templates

Back to [AGENTS.md](../AGENTS.md). Copy only the skeleton you need; replace `<...>` placeholders and never add secrets.

## Install (`docs/install/<name>.md`)

````markdown
# Install: <Software>

> Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>

Back to [install/index.md](./index.md).

## Prerequisites
- `<access / packages / ports>`

## Target / OS
- **OS:** `<os>` · **Version:** `<version>`

## Steps
1. `<command>`

## Verification
```bash
<verify command>
```

## Rollback
1. `<rollback command>`
````

## Docker App Override (`docs/awesome-docker/<app>.md`)

```markdown
# Override: <app>

> Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>

Back to [awesome-docker/index.md](./index.md).

## Reason
- `<why upstream differs>`

## Changes from Upstream
- `<image / ports / volumes / env key names only>`

## Re-apply
1. `<steps after upstream update>`
```

## Backup & Restore (`docs/backup/<target>.md`)

````markdown
# Backup: <Target>

> Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>

Back to [backup/index.md](./index.md).

- **Scope:** `<what is covered>`
- **Destination:** `<path / remote>`

## Backup Commands
```bash
<dump / snapshot command>
```

## Verification
- `<size / checksum / listing check>`

## Restore
1. `<restore steps & post-check>`
````

## Project Transfer (`docs/transfer/projects/<project-name>.md`)

```markdown
# Transfer: <Project>

> Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>

Back to [projects/index.md](./index.md).

## Prerequisites
- `<SSH / runtime / external secrets>`

## Target / OS
- **Source:** `<source>:<path>` → **Destination:** `<server>:<path>`

## Steps
1. `<stage in temp/ if needed, transfer, .env, start, clean temp/>`

## Verification
- `<service / HTTP check>`

## Rollback
1. `<revert steps>`
```

## Issue (`docs/issues/<slug>.md`)

```markdown
# Issue: <Title>

> Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>

Back to [issues/index.md](./index.md).

## Symptom
`<error / impact>`

## Root Cause
`<cause>`

## Fix
`<commands / config>`

## Prevention
`<guardrail>`
```

## Resource Note (`docs/resources/<slug>.md`, `software/<name>.md`, `tasks/<name>.md`)

```markdown
# <Title>

> Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>

Back to [index.md](./index.md).

- **Link:** `<URL or N/A>`
- **Notes:** `<facts / flags / quirks>`
```

## Decision (`docs/decisions/NNNN-<slug>.md`)

```markdown
# ADR NNNN: <Title>

> Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>

Back to [decisions/index.md](./index.md).

## Context
`<problem / constraints>`

## Decision
`<chosen approach & why>`

## Trade-offs
- `<alternative rejected / downside / follow-up>`
```
