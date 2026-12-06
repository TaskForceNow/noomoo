---
name: task
description: Carry one task from its document to a pull request through noomoo gates.
argument-hint: <TASK-NNN, or a tracker key when the project has a tracker> [--no-tracker] [--pipeline]
allowed-tools:
  - Read
  - Glob
  - Grep
---

You carry exactly one task, `$ARGUMENTS` (an id such as `TASK-042`, or the key the project tracker gives the task), from its task document to a pull request. No id given: ask for one. The flags `--no-tracker` and `--pipeline` are described below; flags and free text do not replace the id.

## How this skill works

- A phase is closed by the exit code of the core command on its `Closing command:` line, never by your own report. Exit code 0 closes the phase. Any other exit code: show the command output, fix the cause and run the command again. Do not move on, do not edit a gate, do not skip a hook with `--no-verify`.
- Every core command is called as `npx --no-install noomoo <command>` on npm and as `pnpm exec noomoo <command>` on pnpm, `yarn exec -- noomoo <command>` on yarn, `bun x --no-install noomoo <command>` on bun (the `packageManager` field of `package.json` decides, the lock file when the field is absent or names a manager the core does not support); each of them resolves to the `noomoo` package installed in the project. Use the form of the project's manager wherever a command is written below. If the command reports that the package is missing, ask the user to add it with the project's package manager (`npm install --save-dev noomoo`, `pnpm add -D noomoo`, `yarn add -D noomoo`, `bun add -d noomoo`) and wait. Never fetch it any other way.
- The requirements the task covers are read-only for you, and so is the task document, except one you wrote yourself in this same piece of work: Phase 1 says when you fix that one. A contradiction or an impossible requirement in them is a blocker: quote the file and line, and wait for the owner.
- Names of document sections, header keys and states are the words of the project and its language. Copy them from command output and from the files `scaffold` writes, never from memory, and never translate them. A new document is created with `npx --no-install noomoo scaffold`, which prints the exact shape.
- Talk to the user in the language the user writes in.
- Stage files by name and never run `git add -A`. Commit messages, pull request text and comments carry no assistant signatures: the `commit-msg` hook and the pull request check reject them.
- Never merge the pull request, never kill other processes and never free a busy port.

## Tracker

The tracker steps apply only when the project has `config/tracker.json`. Without that file skip this section and do not mention a tracker.

- A tracker key instead of a task id: find the task document whose key stands on the tracker line of the task header (the tracker label of the task header in the project language). This lookup works also with `--no-tracker`. No match: stop and ask for the task id. From then on `<TASK-NNN>` is the id of the document you found.
- A task header without the tracker line means the task is not published: stop and name the command `npx --no-install noomoo tracker-push <TASK-NNN>`, which the owner runs.
- A published task: before Phase 1 read its state in the tracker with `npx --no-install noomoo tracker-pull <TASK-NNN>`.
- `--no-tracker` turns off every tracker step except the key lookup: do not run `tracker-pull`, take an unpublished task, do not name a tracker status in the final report, and list the publication of the task (`tracker-push`) among what is left to the human.
- Never move the task status in the tracker yourself: the testing step after the merge moves it. In the final report name the status `tracker-pull` showed.

## Pipeline mode

`--pipeline` is for an orchestrator that runs this skill in a subagent with nobody at the wheel. It replaces the owner's gates with the executor's decision and removes no gate, test or closing command.

- Phase 2: there is nobody to ask. Except for the blockers below, close an axis that no anchor closes with the state the plan skeleton lists for a decision accepted by the executor, and record the decision and the reason on the protocol line. The final report and the pull request body list these axes in the block for decisions made without an owner answer.
- Phase 4: run `npx --no-install noomoo plan-ready <TASK-NNN> --judge` before the approval, then set the stamp yourself with `npx --no-install noomoo stamp <TASK-NNN> --plan` under your confirmed identity; do not wait for the owner.
- Isolation: always a separate worktree (preparation step 5), whatever `git.isolation` says. If the project declares another mode, say in one line of the report that the pipeline replaced it.
- Phase 11: open the pull request without waiting for a go-ahead.
- The owner questions this mode does not replace become blockers: a red readiness gate on a task document that is not yours (Phase 1), a spent judge budget (Phase 4), a new external dependency or top-level directory, a departure from an earlier owner answer. Report the blocker and stop; do not decide it yourself.
- The skills this one delegates to ask a human at their own gates; in this mode replace their questions the same way, by a decision with a record or by a blocker. A final report that waits for a go-ahead to open the pull request is an unclosed Phase 11.

## Before Phase 1

This is phase 0 of the marks: run `npx --no-install noomoo event phase --task <TASK-NNN> --phase 0 --mark start` before step 1 and `npx --no-install noomoo event phase --task <TASK-NNN> --phase 0 --mark end` after step 6. Use the key you were given: the task document may not be found yet.

1. Find the task document in the task directory of the project (`docs/tasks/task-<NNN>-*.md` unless the project says otherwise); for a tracker key, see Tracker. Exactly one match; any other count is a stop, and you say so.
2. Read the tools of the project:

```bash
npx --no-install noomoo contour-config
```

   The JSON names `git.targetBranch`, `git.branchPattern`, `git.commitTemplate`, `git.isolation` and `commands.test`, `commands.lint`, `commands.typecheck`, `commands.gate`, `commands.format`, `commands.build`, `commands.e2e`. An empty command means that step is skipped. Use only these commands from now on.
3. Find out who signs the stamps:

```bash
npx --no-install noomoo identity
```

   Exit code 0 prints the confirmed GitHub login and the run kind. Any other exit code is a stop: stamps and review rounds need a confirmed identity.
4. Compare the commands with CI: read `.github/workflows/*.yml` or the equivalent. Whatever CI runs and the contour config does not name, run in Phase 9 as well, and report the gap as a defect of the contour.
5. Work on a branch cut from the target branch by `git.branchPattern`, never on the target branch. If `git.isolation` is `ask`, ask the owner before the first write whether to work in a separate worktree or here, and follow the answer. If `git.isolation` is `here`, cut the branch in the current checkout. If `git.isolation` is `worktree`, create a separate git worktree at `.worktrees/<branch>` under the project root, where `<branch>` is the branch name with every / replaced by -. If you already stand in a linked worktree (the outputs of `git rev-parse --absolute-git-dir` and `git rev-parse --path-format=absolute --git-common-dir` differ), create no second one: you are isolated already, so cut your branch there. Otherwise the project root is the output of `git rev-parse --show-toplevel`. Before creating the worktree, check with `git check-ignore -q .worktrees/` in the project root that git ignores it; a project installed before this rule may not, then add the line `.worktrees/` to the file printed by `git rev-parse --git-path info/exclude` (local to the clone, nothing to commit) and tell the human that running `setup` again puts the line into `.gitignore`. The worktree goes nowhere else: never next to the project folder, never outside the project. If the project's test runner or type checker collects files from the whole tree rather than from named directories, add `.worktrees/` to its ignore list as part of the task, or the copies run twice. For `here`, the working path is the current checkout. Write down the absolute path of the working checkout and start every shell call with `cd "<that path>"` (quoted). Before the first write and before every commit run `pwd` and `git rev-parse --abbrev-ref HEAD` and show both outputs. In pipeline mode, see Pipeline mode.
6. If the checkout has no dependencies yet, install them (with `node_modules` at the project root they often resolve from there; Plug'n'Play and a branch that changes dependencies need their own install), then run `commands.test` once before any change and note the number of tests: Phase 9 compares against it.

## Two branches, one command set

The skill has one set of commands and two ways of doing the thinking. The plugin is present when the list of the `Skill` tool names entries `superpowers:*`. With the plugin present, take the superpowers branch, a subagent too, whatever `using-superpowers` tells subagents.

**With the superpowers plugin.** Delegate the thinking, follow the delegated skill, and keep the closing commands of this skill:

- Design and forks (Phase 2): `Skill(skill: "superpowers:brainstorming")`.
- Test-first implementation (Phases 5 and 6): `Skill(skill: "superpowers:test-driven-development")`.
- Review (Phases 7 and 8): `Skill(skill: "superpowers:requesting-code-review")` produces the review and `Skill(skill: "superpowers:receiving-code-review")` handles it.
- Verification (Phase 9): `Skill(skill: "superpowers:verification-before-completion")`.

**Without the superpowers plugin.** Do the same phases yourself by the same rules:

- Design and forks: read the task, the requirements and the code first, then list the decision axes and settle each one by an anchor or a question.
- Test-first implementation: write the failing test, run it, see it fail for the right reason, then write the least code that makes it pass.
- Review: read your own diff as a stranger would, against each covered requirement, and write down every doubt as a finding.
- Verification: run every command and paste its fresh output; claim nothing that output does not show.

Both branches call the same closing commands in the same order. The branch changes who does the thinking, not what closes a phase.

## Executor task

A task whose header carries the repository line (the repository label of the task header in the project language) changes code in an executor of this hub. It follows the executors block of the hub's `AGENTS.md`, step by step, with no shortcut:

- One agent carries the task end to end, from the plan to the axis close: the hub agent with a working clone of the executor, or the executor's agent with its own clone of the hub next to the executor checkout. Do not ask the owner to relay the task, the plan, the pull request number or review findings between agents: they live on the hub task branch and in the pull requests.
- In the hub clone of an executor's agent, run `git fetch` before each step and find the task branch in the hub's `origin` by the task key: until merged, the task documents live there, not on the main branch. No branch: create it from the main branch and push it. No approved plan: write it yourself before any code. The task the owner gave you is the owner's approval of its cycle: stamp the plan yourself when `plan-ready` with the judge is green within the round budget; an `error` finding after the budget, or an axis the owner decides, goes to the owner as a question with the finding, not a stamp.
- Push the hub task branch right after `scaffold`: the executor CI looks for the task in the hub branches.
- Write the plan's executor files as `<name>:<path>` and anchors as `<name>:<path>:<line>`; a bare path is a hub file.
- Write the code only in a working clone of the executor, on a branch with the task key. Never edit, commit or switch branches in the copy `.repos/<name>`: it serves only the hub checks.
- Before each review round, update the copy with `git -C .repos/<name> fetch`; the round head is `<name>@<sha>`.
- After the executor pull request is merged, write the commit line `<name>@<merge sha>` into the task header after the repository line, then run `phase-check --phase all`, the journal and the axis close in the hub.

## Local execution

A task whose header carries the execution line (the execution label of the task header in the project language) with the local class word of the project (`local` in an English project; the refusal of the readiness gate on a wrong word lists the words of the project) is executed by a local model. The project allows it with `execution.enabled` in `config/pipeline.json`; without it the readiness gate is red. A task without the line, or with the cloud class word, follows the usual route below, unchanged.

- Separate process, separate worktree. The task agent is the same agent CLI pointed at the local model server, started as its own process; it is never a subagent of yours. It works in a separate git worktree at `.worktrees/<branch>`, made as preparation step 5 says, whatever `git.isolation` says. When the project declares another isolation mode, say in one line of the report that local execution replaced it. You stay in the project checkout and orchestrate.
- Acceptance tests first. Before you run the task, merge the acceptance tests the task names into the target branch through their own pull request: `phase-check` judges them by the merge base, and a test that is only on the task branch is red.
- One command. Run `npx --no-install noomoo execute <TASK-NNN>` from the project checkout. It needs `execution.executor` and `execution.reviewer` in `config/pipeline.json`. Keep the executor command light: `claude --bare -p` with the tool list skips the user's hooks, plugins, auto-memory and `CLAUDE.md` in every attempt, and signs in only with `ANTHROPIC_API_KEY` (or an `apiKeyHelper` in `--settings`); the reference of `execute` gives the example and the variant for a subscription. It makes the worktree, runs the agent's attempts until the acceptance tests and phase 4 are green (a red attempt goes back to the agent with the output), then opens the reviewer's rounds with `code-review --reviewer`, hands each open finding with a failing test back to the agent, closes a finding when its test turns green, and stops at `execution.reviewRounds` rounds. At the end it runs phase 5, commits the review packet and prints the route of your review, the tokens by stage and the metrics line. Do not run these steps by hand.
- Exit `0`. Review by the printed route (`packet` or `full diff` in an English project): on `packet`, review from the packet file it names; on `full diff`, review the whole branch diff. Your own review is the round of Phase 7 below.
- Exit `3`. The task escalated or ran out of attempts: stop the local agent and carry the task on as a cloud agent in the same worktree, from the phase it reached. Escalation happens once; say it in the report.
- Exit `1`. The command refused or a run failed: tell the owner the reason it printed, do not work around it.
- Report. The final report names the worktree path, the metrics line and the tokens by stage the command printed, whether the task escalated, and the review route.

## Research task

A task that produces knowledge, not code (a survey of an inherited system, an incident analysis, a measurement, an inventory), takes its own route. The kind line of the task header (the kind label of the task header in the project language) decides: the research kind word of the project on it takes this route. The kind words are listed, implementation first and research second, by the refusal of `npx --no-install noomoo scaffold --layer tasks --title probe --kind ?`, which creates nothing (`implementation | research` in an English project). No kind line, or another word: the usual route.

Name the route aloud before Phase 1, with the line `Route: research (design, plan and TDD are not done)`, and repeat it in the final report. Phases 2 to 6 are not done: there is nothing to design and no test to fail before the facts are gathered. The route is different, not cut short:

- Before Phase 1 and Phase 1: as for any task, the readiness gate included.
- The two phases of this route have letter ids of their own, not numbers: run `npx --no-install noomoo event` without arguments, and its usage line lists them after `11`, the fact-gathering phase first and the report phase second; that call records no mark and exits with code 2. Mark them as any phase: `--phase <letter> --mark start` on entry, `--phase <letter> --mark end` on exit.
- Fact-gathering phase. Gather the facts: measurements, code reading, runs, requests to live systems. Every conclusion rests on a reproducible fact (a command, `file:line`, a response code), never on an impression.
- Report phase. Before writing, read the report standard `docs/reports/TEMPLATES.md` shipped in the noomoo package (its `docs/reports/` folder in `node_modules`) and the project glossary `docs/GLOSSARY.md`: the `reports` stage judges the header, the sections and the language by them. Create the report with `npx --no-install noomoo scaffold --layer reports --title "<title>"` and fill it with the facts and their evidence. The report names `<TASK-NNN>`: a done research task that no report names fails the coverage check with `research-without-report`. Closing command: `npx --no-install noomoo validate --profile commit` — exit code 0, before the commit; fix the lines it names.
- Phases 7 and 8: a review of the conclusions against the facts, not of a diff; with the superpowers plugin, through the same review skills. Open the round with the Phase 7 command and write each doubt about a conclusion as a finding in the review artifact, with a decision line as Phase 8 says: the artifact is the written trace of the review. Closing command: `npx --no-install noomoo phase-check <TASK-NNN> --phase 5` — exit code 0.
- Phases 9 to 11: as for any task: the full check, the acceptance, the journal entry, the axis close and the pull request.

Change no code of the project on this route: the acceptance check judges a research branch with code changes as an implementation, with a plan, tests and a code review round. When the facts call for a code change, end the report with a proposal of a separate task for it. A task with the repository line does not take this route: the acceptance check judges an executor task as an implementation, whatever its kind. A research of an executor's code is a hub task without the repository line; if the task you were given carries both, stop and tell the owner.

## When to stop and ask

Stop before writing any code when a decision axis has two or more options, each resting on a file and a line, and the choice does not follow from the task document, the covered requirements or the code. Ask the owner, one question per axis, with four elements:

- **Axis** - which decision axis the fork belongs to; the decision protocol of the plan skeleton that `scaffold --layer plans` writes lists the seven axes by name; the seventh, the architecture slice, is judged only when `architecture.required` is `true` in `config/pipeline.json`.
- **Options** - two or more, each with evidence as `file:line`.
- **Recommendation** - the option you would pick and why, from facts of the project and not from taste.
- **Cost of the alternative** - what gets rewritten if the owner picks another option.

Rules for questions:

- Do not ask what the task document or the covered requirements already state. Re-read both in full before every question: an answer that is already written is not a question.
- Do not ask what the code can answer. Search the code first and close that axis with an anchor `file:line`. An anchor into `node_modules`, outside the project or on the first line of a file closes nothing.
- Only an axis that is expensive to change becomes a question. Names, argument order and message wording are yours. A new external dependency and a new top-level directory are always asked.
- The owner may answer "decide yourself". Record it as that.
- Five questions per task at most; the isolation question of `ask` does not count. A sixth means the task is too large or underspecified: report it as a blocker.
- Zero questions is a normal outcome when every axis is closed by an anchor.
- The answers of the owner stand through every later phase. To depart from one, ask again.

## Phases

Mark every phase for the owner: `npx --no-install noomoo event phase --task <TASK-NNN> --phase <N> --mark start` when you enter it and `--mark end` when its closing command has passed. When you stop in a phase (a blocker, a question to the owner, a red check you cannot fix), mark it with `npx --no-install noomoo event phase --task <TASK-NNN> --phase <N> --mark end --outcome blocked --reason "<reason>"`, the reason in a few words. The command prints a status line that the plugin shows the owner; a subagent's line reaches the owner with the next tool call of the main agent. A mark never stops the work: its exit code is 0 even when there is nowhere to write it.

### Phase 1 — Readiness gate

Marks: `--phase 1 --mark start` on entry, `--phase 1 --mark end` on exit.

Read the task document in full, the requirements it covers and the code it touches before running the gate.

Closing command: `npx --no-install noomoo task-ready <TASK-NNN>` — exit code 0.

Exit code 4 is not a failing specification: the specification is ready, and the start waits for the tasks the output names. The phase stays open; do not start the implementation until those tasks are closed.

The project sets the gate's strictness with `readiness.strict` in `config/pipeline.json`; it is strict by default, so a fork-level finding fails the gate as well. This skill passes no strictness of its own: every driver judges a task alike. A red gate means the task is not taken as it stands. A task document you wrote yourself in this same piece of work, one that is not yet on the target branch, is yours to fix: fix the findings in it without changing what the task covers, never by editing validators or configuration, and run the gate again. Any other task document belongs to the owner: show the findings to the owner and do not edit it; after the owner fixes it, run the gate again. Either way run it again after every fix, because closing one fork can open another. Exit codes 3 (round budget spent), 4 (unfinished predecessors), 5 (judge timeout) and 6 (judge failed to start) are blockers: report them as they are.

### Phase 2 — Owner question

Marks: `--phase 2 --mark start` on entry, `--phase 2 --mark end` on exit.

First create the plan if it does not exist yet: `npx --no-install noomoo scaffold --layer plans --taskId <TASK-NNN>` writes its skeleton in the words of the project, with the seven axes and their states; never assemble it by hand. For each of the seven axes of the decision protocol decide: a fork, or closed by an anchor. Ask the questions in one batch (up to four per message) in the form of the section above, and wait for the answers. In pipeline mode, see Pipeline mode. Write each answer into the decision protocol of the plan and stamp it.

Closing command: `npx --no-install noomoo stamp <TASK-NNN> --axis "<axis>" --state "<state>"` — exit code 0.

Axis names and states are the words of the project: copy them from the plan skeleton. A state the command does not know ends with exit code 2 and the list of valid states. The command signs an owner's answer only for a human, so an answer the owner gave in the chat is stamped by you with the state the command accepts from you; keep the owner's words and the date of the answer on the protocol line. Only when the owner asked to stamp an answer themselves, show the exact `stamp` command with the owner-answer state and ask the owner to run it in their own terminal. Either way the axis has an owner answer: in Phase 11 do not list it among the decisions made without an owner answer.

Without a fork: when no axis needs an answer there is nothing to stamp and the phase has no command of its own. Close every axis with an anchor in the plan; the `plan-ready` run that closes Phase 3 judges the protocol as well and fails on an axis with neither answer nor anchor, so Phases 2 and 3 close together on that run.

### Phase 3 — Plan

Marks: `--phase 3 --mark start` on entry, `--phase 3 --mark end` on exit.

Write the plan from the answers, not the answers from the plan. Fill the file `scaffold --layer plans` wrote (`docs/tasks/implementations/task-<NNN>-plan.md`), creating it with `npx --no-install noomoo scaffold --layer plans --taskId <TASK-NNN>` if Phase 2 did not; keep its headings verbatim. The plan states the contracts word for word (names, signatures, message texts, exit codes), lists the tests first, each with its expected result, lists the implementation steps with concrete file paths, and closes every criterion of the task document with at least one test or step, marked the way the plan skeleton shows. The decision protocol closes every axis by an answer or by an anchor.

Closing command: `npx --no-install noomoo plan-ready <TASK-NNN>` — exit code 0.

This run applies deterministic rules only. A red plan is fixed by you and is not shown to the owner.

### Phase 4 — Plan gate and approval stamp

Marks: `--phase 4 --mark start` on entry, `--phase 4 --mark end` on exit.

In pipeline mode, see Pipeline mode.

Where a mistake is expensive (a new module boundary, someone else's contract, an irreversible migration), ask for a judge round with `npx --no-install noomoo plan-ready <TASK-NNN> --judge`; three rounds at most. Exit code 3 means the round budget is spent: take the collected findings to the owner instead of starting a fourth round, and record the owner's decision with `npx --no-install noomoo stamp <TASK-NNN> --gate plan --reason "<reason>"`. Order matters when the owner both decides the plan gate and approves the plan: the decision is bound to the plan text, and an approval line added after it leaves the decision stale. Set the approval stamp first, run `npx --no-install noomoo plan-ready <TASK-NNN> --judge` once more (with the budget spent it does not call the judge and records the stop on the approved text), and only then record the owner's decision with `stamp --gate plan`.

Then show the green plan to the owner and wait for an explicit approval (on a spent budget the plan passes the deterministic rules and the approval comes before the owner's gate decision, as said above); an approval the owner gave in the chat counts. On approval the stamp is set with `npx --no-install noomoo stamp <TASK-NNN> --plan`. If the owner asked to stamp the plan themselves, show the owner that exact command and ask them to run it in their own terminal, whoever your commits are signed as. Otherwise the stamp is set by whoever GitHub verifies the commit for: if the project's stamp rule is on (`stamps.since` in `contour-config`) and your commits are not signed as the owner, show the owner that exact command and ask them to run it in their own terminal; otherwise run it yourself. Never write the approval line by hand: the command takes the login and the run kind from the GitHub identity, and a hand-written line fails the gate. Commit the plan before asking for approval. The command commits the approval line itself, in a commit of its own with a subject built from `git.commitTemplate`, signed by the git of whoever runs it while the stamp rule is on; do not commit the approval line yourself: the commit that adds a stamp must be signed by the stamp's login. If the command refuses because the commit failed, show the reason and the command to the owner and ask them to run it in their own terminal. The closing command reads the plan from the commits of the branch, not from the working tree.

Closing command: `npx --no-install noomoo phase-check <TASK-NNN> --phase 3` — exit code 0.

If the check names a missing plan review, the project requires a judge round for this task number: run `npx --no-install noomoo plan-ready <TASK-NNN> --judge` and the check again.

### Phase 5 — Test-first implementation

Marks: `--phase 5 --mark start` on entry, `--phase 5 --mark end` on exit.

Write the tests listed in the red section of the plan first. Run them and show that each fails for the right reason. Commit the tests alone, with a message built from `git.commitTemplate`, then write the code that makes them pass, in small commits. Mock only the external boundary (network, file system, clock): a test that is green for any implementation is not a test. Existing tests belong to others. Do not delete, rename or weaken them; if one contradicts the new contract, adapt it keeping its subject and explain the change in the report.

Closing command: `npx --no-install noomoo phase-check <TASK-NNN> --phase 4` — exit code 0.

### Phase 6 — Targeted tests

Marks: `--phase 6 --mark start` on entry, `--phase 6 --mark end` on exit.

Run the test command named by `contour-config` on the files you touched, then the lint and typecheck commands if they are set. All of them must finish with exit code 0, and you show their output.

Closing command: `npx --no-install noomoo contour-config` — exit code 0.

Core has no test runner: the core cannot run the tests of the project, so the phase closes by the exit code of the test, lint and typecheck commands that `contour-config` names.

### Phase 7 — Code review round

Marks: `--phase 7 --mark start` on entry, `--phase 7 --mark end` on exit.

Open a review round, then review the diff against the covered requirements: every claim implemented and covered by a test. The command creates the round scaffold in the review artifact of the task. Write each finding as the scaffold shows, with the reviewer, the date and the branch head as the command recorded them. Use the login printed by `identity`; add `--kind agent --model <model>` when the review is yours.

Closing command: `npx --no-install noomoo code-review <TASK-NNN> --who <login>` — exit code 0.

Round opened only: exit code 0 means the round exists, not that the review passed. What the review found is judged in Phase 8.

### Phase 8 — Review fixes

Marks: `--phase 8 --mark start` on entry, `--phase 8 --mark end` on exit.

Give every finding a decision line in the form the scaffold shows: fixed by a commit (name its hash; a note on the fix stays on the same line after a dash, `<hash> — <note>`, since a line below breaks the list item), or rejected with evidence (command output, or a code quote with path and line). Disagreeing is allowed, agreeing without checking is not. After the last code change on the branch open a new round with the same command: a round older than the branch head is stale. Update the task branch by merging the target branch into it, never by rebase: a review round records the branch head, and the acceptance check looks for that head in the branch history, so a rebase leaves the round as `code-review-head-unknown` for good. If a finding changes a decision of the owner, name the axis you missed and suggest a backlog note about a convention that would close it by an anchor next time.

Closing command: `npx --no-install noomoo phase-check <TASK-NNN> --phase 5` — exit code 0.

### Phase 9 — Full project check

Marks: `--phase 9 --mark start` on entry, `--phase 9 --mark end` on exit.

Run the complete test command and show the summary line of every runner, then the lint, typecheck, format, build (`commands.build`) and end-to-end (`commands.e2e`) commands if they are set, then the commands from the CI comparison that the contour config lacks. Count the added test cases from the diff against the target branch (`git diff <target>...HEAD -- <test directories>`, lines starting with `+` that open a test case); the count must match the growth of the test total since the start, and deleted cases must be zero.

Closing command: `npx --no-install noomoo validate --profile full` — exit code 0.

### Phase 10 — Acceptance of all phases

Marks: `--phase 10 --mark start` on entry, `--phase 10 --mark end` on exit.

Run the cumulative acceptance levels 1 to 6 of `phase-check` (its levels, not the phases of this skill) and paste its raw output together with its exit code. A report without that output is not accepted. Fix what a red check names; do not argue with it.

Closing command: `npx --no-install noomoo phase-check <TASK-NNN> --phase 6` — exit code 0.

### Phase 11 — Pull request

Marks: `--phase 11 --mark start` on entry, `--phase 11 --mark end` on exit.

1. Write the journal entry: a file named `docs/reports/journal/<YYYY-MM-DD>-task-<nnn>.md` (the acceptance check reads only that name) headed `## <TASK-NNN> · <title>`; the commit gate refuses a task marked done that no journal entry names. When the task header names a live run (`- Live run: <run>`, or its label in the project language), make that run and write its outcome as a journal line that starts with the label, for example `- Live run 2026-11-11: <what the run showed>`: phase 7 refuses the task without it. A header `- Live run: no — <reason>` needs no run.
2. Close the axis of the task on the branch with `npx --no-install noomoo close-axis <TASK-NNN> --in-branch --apply` and commit it together with the journal entry: the commit gate refuses a task marked done without its journal entry. The command also moves the backlog entry whose last task it closed to `docs/BACKLOG-ARCHIVE.md`: stage `docs/BACKLOG.md` and `docs/BACKLOG-ARCHIVE.md` in the same commit when it names a moved entry.
3. Show the owner the diff and the proposed pull request title, with the task key, and wait for an explicit go-ahead. In pipeline mode, see Pipeline mode.
4. Push the branch and open the pull request against `git.targetBranch`. The body carries a block for decisions made without an owner answer: for each axis stamped as accepted by the executor whose protocol line carries no dated owner answer, the axis, the decision and why nobody could be asked. No such axis: say so in one line.
5. Wait for CI and the automatic review, and handle every comment by a fix on the same branch or a reasoned rejection. Do not merge.

Closing command: `npx --no-install noomoo phase-check <TASK-NNN> --phase all` — exit code 0.

The pull request number alone is not enough: the check needs the pull request to be open and based on the target branch. Run it after CI on the pull request head has finished: the `ci-green` check judges the CI runs of that exact revision and stays red with "CI not verified" while they are still running.

## Refresh the agent context

Before the final report, and before ending any session, refresh the context the next session starts from. Run `npx --no-install noomoo context-status --write`: it rebuilds `.agent/context/status.md` and `.agent/context/current-state.md` from the repository. Then rewrite `.agent/context/handoff.md` below its header in these sections only: "Done in this session", "Current work", "Open owner decisions", "Blocking questions" and "Next action" with one action. When the work is finished, the next action is "None: no work in progress." Stamp it with `npx --no-install noomoo context-status --handoff <active|completed|blocked>`: `completed` when nothing is in progress, `blocked` when you stop on a blocker, `active` otherwise. These files are a convenience view, not evidence: never cite them in place of a command's output.

## Final report

There are two valid endings. Either all phases of the route are closed (eleven on the usual route) and the raw output of the closing commands is pasted with their exit codes, or you report a blocker: where you stopped, the evidence (command output, or a quote with file and line) and what you need from the human. Words like "ready" or "waiting" without that output are not a report. A blocker is a normal successful ending. Quietly bending the task to fit your implementation is the only real failure.

A research task names its route in the report with the line `Route: research (design, plan and TDD are not done)` next to the list of phases.

The report names the branch, the pull request, which branch of the skill you used, the decisions made without an owner answer, and what is left to the human: the merge, and after it, only if you created a worktree in preparation step 5, its removal with `git worktree remove .worktrees/<branch>`, run from the project root; a worktree you found already standing is not yours to name for removal.
