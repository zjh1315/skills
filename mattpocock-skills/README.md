# Matt Pocock Skills

Agent skills for real engineering — not vibe coding.

A collection of 22 composable, model-agnostic skills that solve the four biggest failure modes in AI-assisted development:

1. **Misalignment** — the agent didn't do what you want
2. **Verbosity** — the agent doesn't speak your project's language
3. **Broken code** — no feedback loops
4. **Architecture decay** — a ball of mud

## Source

- **Repository**: https://github.com/mattpocock/skills
- **Author**: Matt Pocock (https://www.aihero.dev)
- **License**: MIT
- **Original version**: 1.1.0 (package.json) / 1.2.0 (plugin.json)

## What's Included

22 skills across two categories, split by invocation mode.

### User-Invoked Skills (13)

Reachable only when you type the skill name.

| Skill | Description |
|-------|-------------|
| `ask-matt` | Router — asks which skill or flow fits your situation |
| `grill-me` | Relentless interview to sharpen a plan or design (no codebase needed) |
| `grill-with-docs` | Grilling session that also builds domain model, CONTEXT.md, and ADRs |
| `handoff` | Compact the current conversation into a handoff document |
| `teach` | Teach a concept over multiple sessions using the current directory |
| `writing-great-skills` | Reference for writing and editing skills well |
| `triage` | Move issues through a state machine of triage roles |
| `improve-codebase-architecture` | Scan for deepening opportunities, present as HTML report |
| `setup-matt-pocock-skills` | Configure repo (issue tracker, triage labels, doc layout) |
| `to-spec` | Turn the conversation into a spec and publish to issue tracker |
| `to-tickets` | Break a plan into tracer-bullet tickets with blocking edges |
| `implement` | Build work described by a spec or tickets, driving TDD |
| `wayfinder` | Plan huge multi-session efforts as decision ticket maps |

### Model-Invoked Skills (9)

Reachable by you or automatically by the agent when the task fits.

| Skill | Description |
|-------|-------------|
| `grilling` | The reusable interview loop behind grill-me and grill-with-docs |
| `tdd` | Test-driven development with red-green-refactor loop |
| `code-review` | Two-axis review (Standards + Spec) as parallel sub-agents |
| `codebase-design` | Deep-module vocabulary (module, interface, depth, seam) |
| `domain-modeling` | Build and sharpen a project's domain model |
| `diagnosing-bugs` | Disciplined 6-phase diagnosis loop for hard bugs |
| `prototype` | Throwaway prototype to answer a design question (logic or UI) |
| `research` | Background agent that investigates against primary sources |
| `resolving-merge-conflicts` | Resolve git merge conflicts hunk by hunk |

## Main Workflow

```
idea → /grill-with-docs → /to-spec → /to-tickets → /implement (→ /tdd → /code-review)
```

## Support Files

Each skill may carry additional reference files alongside `SKILL.md`:

- `codebase-design/` — DEEPENING.md, DESIGN-IT-TWICE.md
- `diagnosing-bugs/scripts/` — hitl-loop.template.sh
- `domain-modeling/` — ADR-FORMAT.md, CONTEXT-FORMAT.md
- `improve-codebase-architecture/` — HTML-REPORT.md
- `prototype/` — LOGIC.md, UI.md
- `setup-matt-pocock-skills/` — domain.md, issue-tracker-github.md, issue-tracker-gitlab.md, issue-tracker-local.md, triage-labels.md
- `tdd/` — mocking.md, tests.md
- `triage/` — AGENT-BRIEF.md, OUT-OF-SCOPE.md
- `teach/` — GLOSSARY-FORMAT.md, LEARNING-RECORD-FORMAT.md, MISSION-FORMAT.md, RESOURCES-FORMAT.md
- `writing-great-skills/` — GLOSSARY.md

## Omitted Files

The following source files were **not** included in this Qoder plugin:

- `agents/openai.yaml` — Codex-specific UI metadata, not used by Qoder
- `.claude-plugin/` — Claude Code plugin manifest, replaced by `.qoder-plugin/`
- `docs/` — Human-facing documentation pages (published at aihero.dev)
- `.changeset/`, `.github/`, `scripts/` — Release infrastructure
- `skills/in-progress/`, `skills/deprecated/`, `skills/misc/`, `skills/personal/` — Non-promoted skills

## Setup Notes

1. Run `/setup-matt-pocock-skills` once per repo to configure the issue tracker, triage labels, and domain doc layout.
2. Skills like `triage`, `to-spec`, and `to-tickets` depend on this configuration.
3. Soft-dependency skills (`tdd`, `diagnosing-bugs`, `improve-codebase-architecture`) work without setup but produce sharper output when `CONTEXT.md` and ADRs exist.

## Adaptation Notes for Qoder

- **Frontmatter**: Converted from Claude Code format (`disable-model-invocation: true`) to Qoder format (`user-invocable: true/false`).
- **Version**: Set to 1.2.0 matching the source plugin.json.
- **Sub-agent references**: Skills like `code-review` and `improve-codebase-architecture` reference "the Agent tool with subagent_type=Explore" — these should map to Qoder's equivalent subagent capabilities.
- **Cross-skill references**: Skills reference each other via `/skill-name` prose invocation, which is preserved as-is.
