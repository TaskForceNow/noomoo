# noomoo

[![license: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE) ![platforms: Windows | macOS | Linux](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-blue) ![languages: 8](https://img.shields.io/badge/languages-8-brightgreen) ![Claude Code: plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757) ![Codex: plugin](https://img.shields.io/badge/Codex-plugin-10A37F)

**English** · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md)

## Don't trust the agent. Trust the system.

**noomoo is an engineering harness for agentic software development.**

Let coding agents plan, build, test, review, and ship software inside rules your team can actually enforce.

Instead of trusting what an agent says it did, noomoo checks what happened in the repository.

Built for teams moving from AI-assisted coding to autonomous software delivery.

## AI made coding cheap. Verification is the new bottleneck.

Coding agents can already implement features, fix bugs, run tests, open pull requests, and respond to review. The question is no longer: **Can the agent write the code?** The real questions are:

- Did it understand the requirement?
- Did it stay inside the task?
- Did it follow the architecture?
- Did it actually add the tests?
- Did those tests really run?
- Is the review still valid after the latest change?
- Is “done” a fact — or just something the agent said?

## The agent cannot talk its way around the gate.

| Agent | noomoo |
|---|---|
| “All tests pass.” | **Show the test result for this exact revision.** |
| “I reviewed the change.” | **Show a fresh review artifact for the current code.** |
| “I only changed what the task required.” | **Show the diff and prove the scope.** |
| “The task is done.” | **Prove it.** |

Natural-language status is not proof. **Repository state is proof.**

## Humans steer. Agents execute. noomoo verifies.

1. **Define the outcome.** Requirements, use cases, features, and tasks form a traceable chain. The task says **what must be true**, not how the agent should code it.
2. **Prove the task is executable.** Before work begins, noomoo checks structure, boundaries, links, and ambiguity. If the task cannot be executed without guessing, work does not start.
3. **Plan before changing code.** The implementation plan becomes a versioned artifact covering implementation, contracts, tests, and decisions.
4. **Let the agent work.** The coding agent implements, tests, reviews, fixes, and prepares delivery in an isolated branch or worktree.
5. **Verify what actually happened.** noomoo checks Git, files, AST, tests, review artifacts, CI, and project-specific invariants.
6. **Move forward only with proof.** If the required facts exist, the work moves forward. If they do not, it stops.

## Instructions are guidance. noomoo is enforcement.

`CLAUDE.md`, `AGENTS.md`, prompts, and skills are useful. But they still depend on the agent reading, remembering, interpreting, and following them. noomoo is complementary.

CI tells you whether the code builds and tests pass. **CI checks the code. noomoo checks the development lifecycle around it.**

**Let agents do more work. Stop trusting them to grade their own homework.**

---

## noomoo for Claude Code and Codex

noomoo is the engineering control layer for coding agents. It checks what actually happened in the repository instead of trusting what an agent says it did: deterministic checks over documents, Git, tests and CI, lifecycle gates bound to the current revision, review state and project status.

This plugin brings noomoo workflows into Claude Code and Codex as skills. Every skill calls the noomoo core package installed in your project; the core is the source of truth for validation and acceptance. A phase of work is closed by the exit code of a core command, not by the agent's report. The plugin does not replace Git, your tests, your CI or your repository policy. You can run the full pipeline with Claude Code, with Codex alone (no Claude Code installed), or directly from the CLI.

## Requirements

The plugin does not install the core: add the noomoo package to each project yourself. Without it, the skills ask you to install it and stop.

- Node.js 20 or newer and Git.
- The noomoo core package in the project, added with the package manager the project already uses:

```bash
npm install -D noomoo
pnpm add -D noomoo
yarn add -D noomoo
bun add -d noomoo
```

- GitHub CLI (`gh`), signed in, for the steps of `noomoo:task` that read the pull request, its CI runs and the reviewer identity.

Superpowers is optional: when it is installed, `noomoo:task` delegates design, test-first implementation, review and verification to its skills; without it, the skill does the same phases itself. Both paths close each phase with the same core commands.

## Get started

1. Install the core package as shown above.
2. Run `/noomoo:setup` in Claude Code or `$noomoo:setup` in Codex. It shows the installation plan and changes nothing until you confirm. The same from a terminal: `npx --no-install noomoo setup` prints the plan, `npx --no-install noomoo setup --yes` applies it and records it in `.noomoo/setup-manifest.json`. Setup also creates `AGENTS.md` and `.codex/config.toml` (with the local `noomoo mcp` server for Codex).
3. If you use Codex without Claude Code, set `"judge": { "provider": "codex" }` in `config/pipeline.json` (or `NOOMOO_JUDGE_PROVIDER=codex`) so model-based gates run through Codex CLI.
4. Land the installation on your main branch with its own pull request from a service branch such as `chore/noomoo-setup`.
5. Run `/noomoo:start` (Claude Code) or `$noomoo:start` (Codex) to see where the project stands and what to do next.

`noomoo:rollback` removes the installation by its manifest: it shows the plan first and keeps files you changed after setup.

## From idea to pull request

noomoo covers the whole delivery flow, and each step leaves a document or a fact that the next step checks:

1. **Intake.** `noomoo:intake` turns raw material into a proposal for the owner.
2. **Specification.** `noomoo:spec` describes the work as a traceable chain: requirement → use case → feature → task.
3. **Design.** `noomoo:architect` writes decision records, architecture slices and data documents.
4. **Readiness.** A task is taken into work only when the readiness gate finds it executable without guessing.
5. **Plan.** The implementation plan is a versioned document, reviewed and approved before code changes.
6. **Delivery.** `noomoo:task` carries the task through test-first implementation, review and full verification to a pull request.
7. **Report.** `noomoo:report` records findings or a change to a live system with its evidence.

Document templates and the review rubrics ship with the core package (`node_modules/noomoo/docs/`). Documents are created with `noomoo scaffold`, which prints the exact shape, so names, sections and links stay checkable.

## Skills

Invoke skills as `/noomoo:<skill>` in Claude Code and `$noomoo:<skill>` in Codex.

| Skill | What it does |
|---|---|
| `noomoo:start` | Shows where the project stands and the next step, from `noomoo next`. |
| `noomoo:status` | Shows the project status: guard, last check, open work, items that need attention. Read-only; it does not run a validation to redraw the status. |
| `noomoo:doctor` | Checks the noomoo installation in the repository. Read-only, works before setup. |
| `noomoo:setup` | Installs noomoo into the repository: shows the plan, applies it on a yes. |
| `noomoo:rollback` | Rolls the installation back by its manifest: shows the plan, applies it on a yes. |
| `noomoo:validate` | Checks the project documentation with `noomoo validate`. Writes nothing. |
| `noomoo:spec` | Describes a new piece of work as requirement, use case, feature and task before it is built. |
| `noomoo:task <TASK-NNN>` | Carries one task from its document to a pull request through noomoo gates. The task delivery entry point. |
| `noomoo:architect` | Writes a decision record, an architecture slice or a data document. |
| `noomoo:intake` | Turns raw material or a forwarded message into an intake proposal for the owner. |
| `noomoo:report` | Writes a report of findings or of a change made to a live system, with its evidence. |
| `noomoo:doc-review` | Reviews the meaning of the project documents: subagents judge groups of statements and walk the scenarios, a fresh pass tries to refute every blocker and major finding. Writes nothing to the documents. |

## What the plugin runs

The skills run the core with the project's own package manager and never download it: `npx --no-install noomoo`, `pnpm exec noomoo`, `yarn exec -- noomoo` or `bun x --no-install noomoo`. If the package is missing, the skill asks you to install it and stops.

The skills pre-approve no shell command and no file change. Your agent (Claude Code or Codex) asks you before each core command and each edit; from that prompt you can allow a command for the project.

The plugin has no hooks: it runs nothing by itself, only the skills you call.

The plugin itself installs nothing into Git or GitHub. When you confirm setup, the core can add Git hooks in `.githooks/` (`pre-commit` and `pre-push` run the documentation checks, `commit-msg` rejects AI signatures), `.codex/config.toml` (the local `noomoo mcp` server for Codex), and the GitHub Actions workflow `.github/workflows/noomoo.yml`. When noomoo manages project hooks, setup may configure `core.hooksPath` for the noomoo-managed hook directory. Existing user-managed hook configuration is preserved according to setup ownership rules. Setup does not change branch protection, webhooks or secrets on GitHub. `noomoo:rollback` removes all of it.

`noomoo:task` works on a separate branch, in a Git worktree under `.worktrees/` when the project asks for it. It pushes the branch and opens a pull request only after you give an explicit go-ahead, and it never merges.

## Data and network access

- The plugin contains no network code and no telemetry. The public noomoo core package contains no telemetry sender.
- The core writes inside your repository: documents, configuration, Git hooks, a CI workflow, and a local git-ignored command log `docs/validation/events.jsonl`. Setup shows every file it will create before it writes.
- Commands that read a pull request, CI runs or the reviewer identity call the GitHub API with your token or your `gh` login.
- Model-based review (`task-ready`, `plan-ready --judge`, `estimate`) starts the configured judge CLI installed on your machine (Claude CLI by default, or Codex CLI when `judge.provider` is `codex`; OpenCode and Antigravity CLIs are also supported by the core) with read-only permissions and passes it the text of the document under review. That text goes to the chosen provider under your own account and terms.
- Git, `gh`, Claude Code and Codex talk to their own services under their own authentication and policies.

## Install the plugin

### Claude Code

Install the plugin in Claude Code from the marketplace in this repository:

```bash
/plugin marketplace add TaskForceNow/noomoo
/plugin install noomoo@noomoo
```

On Claude Code 2.1.275 or newer, the same in one command:

```bash
/plugin install noomoo --marketplace TaskForceNow/noomoo
```

The Claude plugin directory listing will be the second channel once it is available.

As a fallback, load the release archive for one session. Download `noomoo-plugin-<version>.zip` and `SHA256SUMS` from the same noomoo [release](https://github.com/TaskForceNow/noomoo/releases), check the archive, then start Claude Code with it:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
claude --plugin-dir noomoo-plugin-<version>.zip
```

Use the plugin archive of the same release as the core package installed in your project.

### Codex

Install the plugin in Codex from the marketplace in this repository:

```bash
codex plugin marketplace add TaskForceNow/noomoo
codex plugin add noomoo@noomoo
```

This makes all 12 skills available in Codex as `$noomoo:<skill>` (for example `$noomoo:setup`, `$noomoo:start`, `$noomoo:status`, `$noomoo:task`).

To run the entire pipeline with **Codex alone (without Claude Code installed)**:

1. Run `npx --no-install noomoo setup --yes` (or `$noomoo:setup`). Setup writes `AGENTS.md` and `.codex/config.toml`, connecting the local `noomoo mcp` server (`noomoo_status`, `noomoo_next`, `noomoo_validate`, `noomoo_doctor`, `noomoo_evidence`, `noomoo_gate`) in projects you mark as trusted in Codex.
2. Point model-based gates (`task-ready`, `plan-ready --judge`, `estimate`) to Codex CLI in `config/pipeline.json`:

```json
{
  "judge": {
    "provider": "codex"
  }
}
```

You can also override the provider per session with `NOOMOO_JUDGE_PROVIDER=codex`, set a custom Codex judge model via `judge.codexModel` (or `NOOMOO_CODEX_JUDGE_MODEL`), and point to a non-PATH executable via `CODEX_BIN`.

## Projects on noomoo 2.x

noomoo 3.0.0 is the current line for new installations. Existing projects on noomoo 2.x should remain pinned to their current version until the supported 2.x → 3.x migration path is available.

## Documentation

Public documentation: https://noomoo.dev

## License

Apache-2.0.

noomoo is designed around a simple rule:

> Don't trust the agent. Trust the system.
