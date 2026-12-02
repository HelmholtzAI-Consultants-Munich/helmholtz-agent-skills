# test-debloat

## What it does

Prune phantom, trivial, redundant, and overly granular tests from a test suite.

## When to use

Use when reviewing, simplifying, or cleaning up a test suite to remove redundant coverage,
always-passing assertions, and overly fragmented tests while keeping meaningful behavioral checks.

## Install

```bash
npx skills add HelmholtzAI-Consultants-Munich/helmholtz-agent-skills@test-debloat
```

## Install in Claude Science

**Skills → Add skill → Import from GitHub**, then paste:

```
https://github.com/HelmholtzAI-Consultants-Munich/helmholtz-agent-skills
```

Select `development-skills`. [Walkthrough](../claude-science.md).

## Source

- [SKILL.md](../../plugins/development-skills/skills/test-debloat/SKILL.md) in this repository
- [helmholtz-agent-skills](https://github.com/HelmholtzAI-Consultants-Munich/helmholtz-agent-skills)
