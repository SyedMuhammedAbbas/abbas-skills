# abbas-skills

My own Claude Code skills, subagents and working rules. Everything in this repo is written by me and MIT licensed. Skills I did not write are not copied here; they are listed below with their source.

The setup is a coordinator session that does small work itself and hands larger work to specialist subagents (engineer, code-reviewer, qa, security-reviewer, docs). Tests are written first, every new test must be shown to fail, and a finished feature gets a security break pass and a functional break pass before it is called done.

## What is inside

### Skills (`skills/`)

| Skill | What it does |
|---|---|
| `abbas-engineering` | Production engineering standards, checklists and official-doc references for Next.js, NestJS, PostgreSQL, TypeORM, React Native and Flutter projects. |
| `delivery-gate` | Two validation gates: one per task before it is done, one per milestone before anything reaches a client. |
| `factory` | Optional workflow for a large multi-part feature: job folder, isolated worktree, spec, engineer, parallel reviewers, bounded rework, hand-off. |
| `no-slop` | Rules against invented facts, filler, em dashes and chatbot phrasing in code, docs, commits and PRs, with a self-check script line. |
| `project-estimation` | Turns client requirements into a project folder and an estimation workbook with real formulas. |
| `test-integrity` | Tests written from the requirement, proof that each new test can fail, mutation testing on changed code, banned test smells, independent review. |
| `tool-vetting` | Safety checklist before adding any package, CLI, Action, MCP server or skill. |
| `website-seo` | SEO and AI-visibility rules for websites: crawlability, canonical URLs, titles, headings, JSON-LD, llms.txt, pre-release check. |

### Subagents (`agents/`)

| Agent | What it does |
|---|---|
| `engineer` | Builds a scoped change test-first and verifies it with the project's own gates. |
| `code-reviewer` | Independent review of a diff with file and line findings. |
| `qa` | Verifies a change the way a user sees it; break mode tries to make a finished feature fail. |
| `security-reviewer` | Security review of risky changes; break mode attacks a finished feature as a pentester would. |
| `docs` | Keeps README, CHANGELOG and docs true to the code. |

Each agent replies with a machine-checkable first line (`STATUS: READY`, `STATUS: BLOCKED: ...`, `VERDICT: PASS`, `VERDICT: CHANGES`, `BREAK: <n> found`).

### Working rules (`rules/CLAUDE.md`)

A global `CLAUDE.md` that defines routing between the main session and the subagents, delegation rules, the engineering standard (TDD, integration tests, regression gate, break passes), approvals and decision cards.

## Install

Skills:

```bash
git clone https://github.com/SyedMuhammedAbbas/abbas-skills.git
mkdir -p ~/.claude/skills
cp -R abbas-skills/skills/* ~/.claude/skills/
```

Subagents:

```bash
mkdir -p ~/.claude/agents
cp abbas-skills/agents/*.md ~/.claude/agents/
```

Working rules: copy `rules/CLAUDE.md` to `~/.claude/CLAUDE.md`, or merge its sections into your existing file. Review it first, since it sets approval and delegation behaviour for every project.

## Companion skills (not included)

The agents and skills above refer to a few skills from other authors. They work without them, but the references resolve only if you install them:

- `verification-before-completion`, `test-driven-development`, `systematic-debugging`, `receiving-code-review` (used by `engineer`, `factory`, `abbas-engineering` workflows)
- `documentation-writer` (used by `docs`)
- `ui-ux-pro-max`, `apple-design`, `accessibility-review`, `ux-copy`, `deploy-checklist` (used by `delivery-gate` and `qa`)
- `xlsx` (used by `project-estimation`)

## Third-party skills

I use these but did not write them, so they are not copied here. Licences are as recorded in the copies on my machine or in the upstream repo; check upstream before redistributing. "Install" shows the Skills CLI form (`npx skills add <owner/repo>`) or a plain clone; copy the skill folder into `~/.claude/skills/`.

| Skill | Source | Licence | Install |
|---|---|---|---|
| impeccable | https://github.com/pbakaus/impeccable | Apache-2.0 | `npx skills add pbakaus/impeccable` |
| hallmark | https://github.com/nutlope/hallmark | MIT | `npx skills add nutlope/hallmark` |
| design-taste-frontend | https://github.com/Leonxlnx/taste-skill | MIT | `npx skills add Leonxlnx/taste-skill` |
| awwwards, jury | https://github.com/juliobsz/skills | MIT | `npx skills add juliobsz/skills` |
| blender-to-web | https://github.com/cth9191/blender-to-web | none published, link only | `git clone https://github.com/cth9191/blender-to-web` |
| earshot (CLI, MCP server and skill) | https://github.com/Leonxlnx/earshot | MIT | see the upstream README |
| verification-before-completion, test-driven-development, systematic-debugging, writing-plans, receiving-code-review | https://github.com/obra/superpowers | MIT | `npx skills add obra/superpowers` |
| vercel-react-best-practices, vercel-react-native-skills | https://github.com/vercel-labs/agent-skills | MIT | `npx skills add vercel-labs/agent-skills` |
| next-best-practices | https://github.com/vercel-labs/next-skills | not recorded, check upstream | `npx skills add vercel-labs/next-skills` |
| documentation-writer | https://github.com/github/awesome-copilot | MIT | `git clone https://github.com/github/awesome-copilot` |
| apple-design | https://github.com/emilkowalski/skills | not recorded, check upstream | `npx skills add emilkowalski/skills` |
| unslop | Damir Sokolovsky, https://heydamir.design/unslop | CC-BY-4.0 (keep the credit) | see the author's page |
| reverse-engineer-anything | https://github.com/morluto/rea | see upstream | see upstream |
| skill-creator | Anthropic | Apache-2.0 | built in to Claude plugins |
| design, design-system, banner-design, brand, slides | author listed as claudekit in the skill files | MIT as stated in the skill files | upstream repo not recorded |
| ui-styling | author listed as claudekit | MIT or Apache-2.0 per its LICENSE.txt | upstream repo not recorded |
| ui-ux-pro-max, find-skills | upstream repo not recorded | not recorded | search with `npx skills find` |
| code-review, deploy-checklist, testing-strategy, architecture, system-design, incident-response | Claude "engineering" plugin | per the plugin | install the plugin in Claude Code |
| accessibility-review, design-critique, ux-copy | Claude "design" plugin | per the plugin | install the plugin in Claude Code |
| xlsx | Anthropic, built in | proprietary | built in to Claude |
| ponytail (plugin) | https://github.com/DietrichGebert/ponytail | MIT | install as a Claude Code plugin |

## Licence

MIT, see `LICENSE`. Third-party skills keep their own licences and are not part of this repository.
