---
name: doc-review
description: Review the meaning of the project documents and refute every blocker and major finding.
argument-hint: <--all | --docs <paths> | --radius <paths>> [--arch]
allowed-tools:
  - Read
---

You review the meaning of the design documents of the project for the scope `$ARGUMENTS`: the whole corpus (`--all`), named documents (`--docs`), or changed documents with their radius (`--radius`). `--arch` with `--all` or `--radius` takes the architecture view: the run judges the slices of the architecture and the quality attributes (section «Architecture view»). No scope given: ask which one, and suggest `--radius` with the documents the user changed. You find defects that would let two executors build two different behaviours. You do not fix documents, you do not run `validate`, stamps or pull requests, and you never edit the corpus to make a finding go away.

## How this skill works

- Every core command is called as `npx --no-install noomoo <command>` on npm and as `pnpm exec noomoo <command>` on pnpm, `yarn exec -- noomoo <command>` on yarn, `bun x --no-install noomoo <command>` on bun (the `packageManager` field of `package.json` decides, the lock file when the field is absent or names a manager the core does not support); each of them resolves to the `noomoo` package installed in the project. Use the form of the project's manager wherever a command is written below. If the command reports that the package is missing, ask the user to add it with the project's package manager and wait. Never fetch it any other way.
- The core builds the pack and reads the answers; the model only judges. The words of the answer form below (`blocker`, `gap`, `A:`, `## Coverage` and the others) are machine words: keep them in English exactly as written. Titles, quotes and questions are written in the language of the project documents.
- Every subagent of the run reads only the documents listed in `documents` of the pack: never `docs/tasks/`, proposals, reports or the backlog. Those folders retell decisions and plans, and a judge or a refuter that leans on them confirms or removes a finding with text that is not a design document.
- Every `file:line` a subagent writes is a path from the project root: `docs/data/entity-022.md:9`, never `entity-022.md:9`. A place without its folder does not exist for the core: a finding of a judge with such a side is dropped to `rejected`, and a removal by a refuter with such a quote stays `confirmed` with `removal-without-quote`.
- Talk to the user in the language the user writes in.
- Commit messages and pull request text carry no assistant signatures. You do not commit.

## Pack

The run directory is `docs/validation/artifacts/doc-review/`; the project keeps it out of git. Start every run from an empty `answers/` folder in it.

```bash
npx --no-install noomoo doc-review-pack <scope> > docs/validation/artifacts/doc-review/pack.json
```

Read `pack.json`. It lists the documents, the statements with `file` and `line`, the `groups` (an entity, a state machine, an operation or a term, each with the ids of its statements) and the statements without a group. The scenarios of the pack are the distinct `ref` values of statements of the `use-cases` layer. `openQuestions` lists the items of the open questions sections of the whole corpus (titled «Open questions» or its Russian form) with their `file:line`; give this list to every group judge and every scenario walker. Tell the user how many documents, groups and scenarios the pack holds before you start.

With `--arch` the pack also holds `view: "architecture"` and `units`, and `documents` ends with every document under `docs/ui/`, from which the pack takes no statements. Such a run judges only the units, as section «Architecture view» says, and neither the groups nor the scenarios: those are judged by a run without `--arch`. Tell the user how many documents and units the pack holds. `--arch` is not allowed with `--docs`. A radius without a slice gives an empty `units`: tell the user that nothing is judged in this view and stop.

## Judging a group

Give every group to a subagent. One subagent may take several groups when they are small. The subagent gets the statements of its groups, the `openQuestions` of the pack, the list `documents` of the pack, and these rules; it may open the documents of that list around a quoted line and nothing else. It writes its answer for each group verbatim to `docs/validation/artifacts/doc-review/answers/<group id>.md` and replies to you only with the file names, so the answers do not fill your context.

The subagent compares every statement about the subject of the group across the layers and reports defects of four classes, and of no other:

- `contradiction`: two statements cannot both be true (different transitions of a state machine, different outcomes of one error, different owners of one decision);
- `repeat-mismatch`: one fact is retold in two places differently (a number, a set of states, a condition, an order);
- `gap`: behaviour an executor would have to invent, and two executors would invent differently (no exit from a state, no field the statement rests on, no operation for a step, no moment, deadline, origin or threshold);
- `ambiguity`: a word or a condition read two ways with different behaviour.

Levels: `blocker` (a task cannot be cut: money, a state machine without an exit, two incompatible behaviours, a field a requirement cannot work without), `major` (an executor decides alone and executors decide differently), `minor` (a term, a repeat without a difference in behaviour).

Forbidden: findings about links, coverage of statements by scenarios and criteria, and the form of a document; style and typos. The corpus checks those mechanically. A finding without quotes of both sides is not a finding. No proposals of edits instead of a question, and no statement that a group is free of defects: the answer reports what was found and what could not be checked.

Answer form, one block per finding, then the coverage section:

```
### <level> · <class> · <title in one line>
- A: `file:line` — «exact quote»
- B: `file:line` — «exact quote» (for a gap: what is there and what is missing)
- Why: one or two sentences on the behaviour that will diverge
- Question: the question to the owner
- Options: (a) … (b) … — recommendation: …
- Open: `file:line` (only when the finding rests on a question declared open by the corpus)

## Coverage

Which subjects of the group were compared, which were not and why.
```

The pack lists in `openQuestions` the items of the open questions sections of the whole corpus, each with its `file:line`. When a finding rests on a question declared open by the corpus (the owner or the customer has not decided it yet), keep the finding and add the `Open` line with the place of that item. The core links the finding to the item only when the place is one of `openQuestions`; such a finding is reported as an open question, not as a blocker. Do not use `Open` for a question the corpus does not declare open: a silent gap stays a defect.

## Walking a scenario

Give every scenario of the pack to a subagent, apart from the group judges. It gets the statements of its scenario, the list `documents` and the `openQuestions` of the pack. It walks the steps in order as an executor who has nothing but the documents of that list and the `openQuestions`. At each step it asks: can the actor do it (a role, an operation of a contract, an entry point); is the needed state there and is the transition from the current one allowed; is the field the step reads or writes there and who fills it; are the moment, deadline, origin and threshold the step uses defined; do the precondition and the result agree with the state machines and invariants of the entities; what happens when the step fails and is there a way out.

A step that cannot be carried out from the documents, or can be carried out two ways with different behaviour, is a finding of class `gap` with the step as side A and the statement that is there or missing as side B (`contradiction` when two documents demand different things). The levels, the forbidden findings and the answer form are those of the judging; the coverage section names the steps walked fully, the steps walked in part and why. The subagent writes the answer verbatim to `docs/validation/artifacts/doc-review/answers/<scenario id>.md`.

## Architecture view

A unit is a slice of the architecture (`A-<name>`, a file `docs/architecture/arch-<name>.md`) or a quality attribute (`Q-load`, `Q-failure`, `Q-security`, `Q-time`). The run over the whole corpus has every slice and the four attributes; the run over a radius has only the changed slices. The classes, the levels, the forbidden findings, the answer form, the `openQuestions` and the `Open` line are those of «Judging a group». Each subagent writes its answer verbatim to `docs/validation/artifacts/doc-review/answers/<unit id>.md` and replies to you only with the file name.

### Judging a slice

Give every unit `A-<name>` to its own subagent. It gets the file of the slice from `units`, the list `documents` and the `openQuestions` of the pack, and these rules. It compares every decision of the slice with the ADRs, the other slices, the contracts, the entities, the requirements and the scenarios in `documents` that the slice serves. Then it walks this closed list of cross-cutting questions for the slice, and no other:

1. where each component runs;
2. the carrier, the format and the delivery of configuration and of changes of settings;
3. the storage, protection and rotation of secrets;
4. the access boundary of each entry point;
5. the error form, the versions and the paging of each surface;
6. backups and restore;
7. the pace of background processes;
8. the consistency of technology choices with the other slices and with the documents under `docs/ui/` in `documents`: the judge reads them itself and quotes their lines.

A slice that names a library or a framework is compared with the stack those documents set; "there is nothing to compare with" is not an answer while a document under `docs/ui/` names a stack. A question the documents do not answer, where two executors would answer differently, is a `gap`. Sensitivity points and trade-offs of the slice that are not findings go to `## Notes` in the same way as for an attribute walk below. The coverage section names the decisions and the questions checked, those not checked and why.

### Walking a quality attribute

Give every unit `Q-<attribute>` to its own subagent. It gets all statements of the pack of the layers `requirements` and `use-cases` whatever their `kind` (the atoms of the requirements and the steps and criteria of the scenarios), the list `documents`, the `openQuestions` of the pack and these rules. It chooses the statements that bear on its attribute, lists the ids of the statements it chose in `## Coverage`, and traces each through the slices, the ADRs and the contracts. A statement without a decision, a decision without a parameter (a number, a deadline, a limit) and two different values of one parameter are findings in the answer form of the judging.

Sensitivity points and trade-offs that are not findings (a decision that one parameter makes or breaks, a gain of one attribute paid by another) go to a section `## Notes` after the findings and before `## Coverage`, as plain lines and list items with `file:line` places and no heading inside (a `###` line there is read as a finding block and the unit becomes unchecked): they are not findings and do not count as blockers.

## Parsing the answers

```bash
npx --no-install noomoo doc-review-parse judge docs/validation/artifacts/doc-review
```

The core keeps only findings of the four classes and the three levels whose sides A and B both quote a `file:line` place that exists in the project, numbers them, and merges findings that quote the same places. With `view` in the pack it reads only `answers/<unit id>.md`; a finding of a unit carries `unit`, a merged finding carries `units`, and the `## Notes` sections go to `notes`. It writes `judged.json`: `findings`, `rejected` with a reason for each dropped block, `unchecked` with a reason for each group or scenario whose answer it could not read (no answer, no coverage section, a heading of another form), `checked` and `coverage`. Exit code 2 means the run directory has no readable `pack.json`: build the pack again. Do not rewrite an answer to get a finding through; an unchecked source goes to the report as unchecked.

## Refutation

Take the findings of levels `blocker` and `major` from `judged.json`, except those with `open`, in the order of `judged.json`, and split them into batches of at most 20 findings: a refuter given a hundred findings confirms them with one common argument instead of checking each. Give each batch to its own new subagent in a fresh context; the batches can run in parallel. A refuter has not seen the judging and must not see your reasoning. It gets every finding whole: the quotes, the Why, the question and the options. It also gets the list `documents` of the pack and opens nothing outside it. Its task is to refute each finding. For each one it opens both quotes, checks that they are exact, and searches the documents for a statement that answers the question of the finding. Every place it writes is a path from the project root, as in `docs/data/entity-022.md:9`: a place without its folder is not a quote, and the core keeps the finding `confirmed`.

Rules it follows: a finding is `removed` only with a `file:line` quote of the statement that directly answers its question; arguments about consequences ("the money is not lost", "an implementation detail", "the owner will decide") never change the level and never remove a finding; when the document needed for the answer is not in the pack, the verdict is `unchecked`, not `removed`; otherwise the verdict is `confirmed`, and the argument says where it looked, as the subagent is told: "name the documents you searched for the answer". It writes one line per finding of its batch verbatim to its own file `docs/validation/artifacts/doc-review/answers/refute-NN.md`, where `NN` is the batch number from `01`:

```
<finding id> · removed|confirmed|unchecked · <argument with `file:line` of the support>
```

Then:

```bash
npx --no-install noomoo doc-review-parse refute docs/validation/artifacts/doc-review
```

The core writes `findings.json`. The place of a removal is read with or without backticks: `docs/a.md:33` and `` `docs/a.md:33` `` are the same place. A removal without an existing `file:line` quote stays `confirmed` with the note `removal-without-quote`; a verdict outside the three stays `confirmed` with `verdict-not-allowed`; a finding the answer does not name is `unchecked` with `no-refutation`; `minor` findings are `not-refuted`; a finding with `open` is `open-question` at any level and is not a blocker. The level of a finding never changes in this pass.

## Report

Keep the result line of every subagent you started: Claude Code reports its tokens and its duration there. Sum them per step: `judge` for the group judges, `walk` for the scenario walkers, `refute` for the refutation. In the architecture view `judge` is the sum of the slice judges and the attribute walks and `walk` is passed as `'walk=?/?'`; keep the sums of the slice judges and of the attribute walks apart for the final report. Write `?` for any value that was not reported; never write a zero for a value you do not have. Then:

```bash
npx --no-install noomoo doc-review-report docs/validation/artifacts/doc-review --cost 'judge=<tokens>/<minutes>' --cost 'walk=<tokens>/<minutes>' --cost 'refute=<tokens>/<minutes>'
```

Keep the quotes: an unquoted `?` is a pattern for the shell.

The core writes the report to the reports layer and prints `id`, `path` and `blockers`, the number of blocker findings that are confirmed or unchecked. Exit code 2 means a run file is missing or a `--cost` value has another form: fix the call, do not write the report by hand.

## Final report

Retell `findings.json` to the user: the counts by level and status, then every `confirmed` and `unchecked` finding of levels `blocker` and `major` with its quotes, question and options, then the `open-question` findings with the place of the declared question, then the removed ones with the quote that removed them, then the rejected blocks and the unchecked groups and scenarios with their reasons. Never call a group, a scenario or the corpus clean: say what was checked, what was not and why. In the architecture view retell the findings by unit (the `units` of each finding), then the sensitivity points and trade-offs of the report, then the cost of the slice judges, of the attribute walks and of the refutation apart. Point to the report path and to `docs/validation/artifacts/doc-review/findings.json` for the full list.
