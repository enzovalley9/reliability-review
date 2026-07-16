# Reliability Review

> Trace production failure and recovery paths.

## INIT PROMPT

Copy this prompt into any agentic LLM session that has filesystem access to this repository:

```text
Install the "reliability-review" skill from this repository for the agent environment in which you are running.

Read this README and plugins/reliability-review/skills/reliability-review/SKILL.md first. Treat plugins/reliability-review/skills/reliability-review as the canonical skill directory. Detect whether the current environment is Claude Code, Codex, or another agent that supports directory-based skills. Prefer the environment's native plugin or marketplace installation command when available. Otherwise, copy or symlink the canonical skill directory into the documented user skill directory, such as ~/.claude/skills/reliability-review for Claude Code or ~/.codex/skills/reliability-review for Codex.

Before making changes, inspect existing installations and preserve user-owned files. Do not overwrite an existing skill without explicit approval. Do not install unrelated components, commit, push, publish, or edit the skill's behavior. After installation, verify that the installed SKILL.md is readable, that its frontmatter name is "reliability-review", and that the agent can discover the skill. Report the exact installation method and destination path. If this environment cannot install directory-based skills, explain the exact limitation and stop.
```

## What it does

Reliability Review examines how production-facing changes behave under partial failure, retries, concurrency, overload, mixed versions, and recovery.

## Why it exists

Happy-path code can still duplicate side effects, acknowledge work too early, leak resources, deadlock, corrupt state, or leave operators without a safe recovery path.

## Capabilities

- Maps entry points, state transitions, side effects, and acknowledgement boundaries.
- Reviews timeouts, retry policy, idempotency, concurrency, resources, and backpressure.
- Checks queue poison handling, migrations, mixed-version behavior, and deployment order.
- Evaluates observability and repeatable recovery.
- Describes a concrete trigger-to-impact failure sequence.
- Recommends the smallest compatible mitigation and a failure test.

## What it is not

- A micro-performance review.
- A generic style review.
- Permission to alter production systems.
- A guarantee about runtime state that was not inspected.

## Workflow

1. Trace the operational path and state transitions.
2. Model success, partial failure, retry, overload, and recovery.
3. Identify concrete failure sequences.
4. Assess existing containment and operator recovery.
5. Assign severity from operational impact.
6. Report findings, unreviewed scope, and verification steps.

## Safety model

The skill is advisory and read-only. It should avoid speculative findings that lack a credible operational sequence.

## Repository layout

```text
.
├── .agents/plugins/marketplace.json       # Codex marketplace
├── .claude-plugin/marketplace.json        # Claude Code marketplace
├── plugins/reliability-review/
│   ├── .codex-plugin/plugin.json          # Codex plugin
│   ├── .claude-plugin/plugin.json         # Claude Code plugin
│   └── skills/reliability-review/
│       ├── SKILL.md                       # shared behavior
│       ├── agents/openai.yaml              # Codex UI metadata
│       ├── evals/evals.json
│       └── assets/                         # when bundled
├── AGENTS.md
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
└── LICENSE
```

The behavioral source of truth is [SKILL.md](plugins/reliability-review/skills/reliability-review/SKILL.md). Both Claude Code and Codex load this same file. Codex-specific UI metadata lives in [openai.yaml](plugins/reliability-review/skills/reliability-review/agents/openai.yaml).

## Bundled resources

- `evals/evals.json` - payment redelivery, online migration, and proportional review scenarios.

## Local installation in Codex

From this repository:

```bash
codex plugin marketplace add .
codex plugin add reliability-review@reliability-review
```

To remove it later:

```bash
codex plugin remove reliability-review
codex plugin marketplace remove reliability-review
```

## Local installation in Claude Code

From this repository:

```bash
claude plugin marketplace add .
claude plugin install reliability-review@reliability-review
```

To remove it later:

```bash
claude plugin uninstall reliability-review@reliability-review
claude plugin marketplace remove reliability-review
```

Both local marketplace flows use the same canonical `SKILL.md` and do not require a GitHub remote.

## Installation from GitHub

Codex:

```bash
codex plugin marketplace add enzovalley9/reliability-review --ref main
codex plugin add reliability-review@reliability-review
```

Claude Code:

```bash
claude plugin marketplace add enzovalley9/reliability-review
claude plugin install reliability-review@reliability-review
```

Public repository: <https://github.com/enzovalley9/reliability-review>

## Manual skill installation

Directory-based agents can use the skill without a marketplace. From the repository root, link it into one or both supported user directories:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
ln -s "$(pwd)/plugins/reliability-review/skills/reliability-review" ~/.codex/skills/reliability-review
ln -s "$(pwd)/plugins/reliability-review/skills/reliability-review" ~/.claude/skills/reliability-review
```

Install only the path needed by the target agent. Use a copy instead of a symlink if the environment cannot follow links, and inspect any existing destination before replacing it.

## Evaluation

Initial review prompts live in [evals/evals.json](plugins/reliability-review/skills/reliability-review/evals/evals.json). They cover intended triggers, important safety boundaries, and at least one near-miss or proportionality case.

The eval prompts are included for maintainer review. They have not yet been benchmarked against a baseline, so this draft does not claim an eval score.

## Automated validation

Run the same structural checks used by CI:

```bash
bash scripts/validate.sh
```

The included GitHub Actions workflow validates the Codex and Claude Code marketplace and plugin manifests, shared skill frontmatter, Codex UI metadata, and eval structure, then runs a secret scan.

## Contributing

Before publication or a pull request:

1. Keep examples fictional and organization-neutral.
2. Validate the marketplace JSON and plugin manifest with `jq`.
3. Parse the `SKILL.md` YAML frontmatter.
4. Search for credentials, personal data, private paths, and internal identifiers.
5. Run or review the bundled eval scenarios.
6. Record behavior changes in `CHANGELOG.md`.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
