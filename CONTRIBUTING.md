# Contributing

## Deciding where your skill goes

First decide what the skill describes:

- **A tool** — belongs in that tool's repository. Open a PR there, then add it to
  [`sources.json`](./sources.json) and, if public, to
  [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json).
- **A scientific method that no single tool owns** — `plugins/method-skills/skills/`.
- **A general development or workflow skill** — `plugins/development-skills/skills/`.
- **A site** (cluster or internal service) — lives behind that site's access boundary. Add it to
  `sources.json` with `"tier": "gated"` and omit it from the public marketplace.

Plugins under `plugins/<plugin>/` are installable bundles; folders under `docs/<category>/` and
headings in [README.md](./README.md) are browsing categories. Add a new local plugin when a set
of skills should be installable independently.

Do not vendor an unchanged upstream skill into `plugins/`. A substantially adapted fork maintained
here belongs in a local plugin with upstream credited in its docs; remove any duplicate external
listing. A skill whose upstream home is unsettled may live temporarily under
`plugins/method-skills/skills/` with the destination noted in `sources.json`.

## Writing the skill

A skill is a self-contained directory:

```
my-skill/
├── SKILL.md          # required: frontmatter + instructions
├── references/       # detail the agent loads on demand
├── scripts/          # code the agent runs; source stays out of context
└── agents/
    └── openai.yaml   # Codex display metadata
```

Frontmatter requires two fields:

```yaml
---
name: my-skill
description: What this does, and when an agent should reach for it.
---
```

Only `description` loads at startup. State what the skill does *and* when to use it; a bare list
of trigger words gives the model nothing to match intent against. Put the procedure in `SKILL.md`
and details in `references/`. Everything a skill references must live inside its directory.

### Portability and no leaked context

Every skill in this repository must apply to any future project, repository, or machine. Before
committing, strip all local or private specifics — including inside examples:

- No hardcoded user or machine paths (`/Users/...`, `/home/...`, `C:\Users\...`); use relative
  paths or `$HOME`/`~`.
- No usernames, colleague names, internal project IDs, private repo URLs, or internal acronyms.
- No assumptions about one repository's layout, tools, or local environment unless the skill
  explicitly documents them as prerequisites.

The only exception is a `gated` site skill hosted behind that site's access boundary.

### Format limits

Enforced by `scripts/lint_skills.py` (from
[Anthropic's Agent Skills spec](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)):

- `name` — 64 characters or fewer, `[a-z0-9-]+`, no `"claude"` or `"anthropic"`, matches directory
  name.
- `description` — 1024 characters or fewer, non-empty, no XML tags.
- Relative links in `SKILL.md` resolve inside the skill directory.
- No junk files (`.DS_Store`, `__MACOSX`, `__pycache__`) and no hardcoded local home paths.

### Codex metadata

`agents/openai.yaml` provides the display name and summary for Codex's skill picker:

```yaml
interface:
  display_name: "Dataset Scouting"
  short_description: "Screen public datasets before you download them"
```

Keep skills model-invokable by default; only set `policy: {allow_implicit_invocation: false}`
(paired with `disable-model-invocation: true` in frontmatter) for strictly manual skills.

## Registering a skill

### Local skill

1. Add `plugins/<plugin>/skills/<skill>/` (`SKILL.md` and `agents/openai.yaml`).
2. Bump the version in `plugins/<plugin>/.claude-plugin/plugin.json` and
   [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json), and list the skill in
   `marketplace.json` and [`sources.json`](./sources.json).
3. Add `docs/<category>/<skill>.md` and update [README.md](./README.md) and
   [docs/claude-science.md](./docs/claude-science.md).

### External source

Add an entry to [`sources.json`](./sources.json). For `public` sources, also add to
[`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json):

- **GitHub plugin** (has `.claude-plugin/plugin.json`) — use `github` or `url` pointing at the
  repository root so plugin-root MCP configs are preserved.
- **Skill-only tree** (no `plugin.json`) — use `git-subdir` with `"strict": false` and list skill
  paths explicitly.

Then add `docs/<category>/<skill>.md` and one bullet in [README.md](./README.md).

### Listing conventions

- **One-line README description** — 120 characters or fewer, user-facing (not the frontmatter
  trigger text). Keep install commands on the docs page.
- **Public skills** — include an **Install in Claude Science** section with the GitHub URL to
  import.
- **Restricted skills** — omit from the public marketplace; add a parenthetical access note on the
  README line (e.g. `(🔒 Restricted Access: …)`) and an **Access** section on the docs page.

| Tier | Meaning |
|---|---|
| `public` | Anyone can clone it. Listed in the public marketplace. |
| `embargoed` | Private while its tool is in early development; goes public with the tool. |
| `gated` | Permanently access-controlled. Not listed in the public marketplace. |

## Before you open a PR

```bash
python3 scripts/lint_skills.py           # format limits, links, junk files, local home paths
python3 scripts/verify_marketplace.py    # marketplace.json and local plugin layout
```

Test locally with `scripts/link-skills.sh` in a fresh session without naming the skill; refine
`description` if it does not trigger.

`main` is protected — land changes via pull request. Coding harnesses and Claude Science install
directly from git, so merging publishes the change.
