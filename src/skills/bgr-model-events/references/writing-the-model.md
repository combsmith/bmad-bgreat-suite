# Writing and validating the model

The language reference defines every field and operator. Keep it open, and copy the shape of its examples rather than guessing. This page holds only the working order, the usual mistakes and how to check.

## Order of writing

Start a new context file with `version: "1.0.0"`, beside `language` and `context`. Slice files have no `version`.

1. Roles, enums and value types, with their limits.
2. Aggregates: identity, state, invariants, refusals, and a lifecycle if there are real states.
3. Events and what each one changes.
4. Commands: who may issue them, how they handle a repeat, fields, preconditions with a rejection each, and the events they emit.
5. Read models, queries, policies, external inputs and translations.
6. Slice files, each with its cases.

**When you change a model that exists,** raise `version` in the same change: MAJOR for a breaking change, MINOR for a safe change in meaning, PATCH for wording or cases. [Domain model changes](https://github.com/combsmith/.github/blob/main/standards/domain-model-changes.md) says which is which and gives the script that checks it, `scripts/compare-domain-models.py`. A breaking change still needs a person's approval. Headless, make it only if the input asks for it, and ask for the approval in your report.

## Where a rule goes

| The rule | Goes in |
|---|---|
| Says what a value can be at all, so that breaking it is bad input and not a refusal | The value type. It has no refused case: the validator rejects such case data |
| Must be true after every event | An aggregate invariant, **and** a precondition on each command that could break it |
| Decides whether one command is allowed, and the caller should hear why | That command's preconditions, with its own rejection |
| Says which roles may do something at all | The command's `issued_by` |
| Says which instances one of those roles may do it to | A precondition on `issuer.id`, limited to that role |
| Says what can follow what | The lifecycle |
| Says what happens when the command is sent twice | The command's `repeat` |
| Picks between two next states | A guard on each transition |

**Order matters.** Preconditions run in the order written, and all of them run before the lifecycle is checked. So a limit can hide the real reason: "too many revisions" for a job that is already closed. Where that matters, make the precondition hold outside its state, with `implies: [<in that state>, <the rule>]`. The lifecycle then gives its own refusal. Do not do this to a rule that the event is built from, such as "the reservation exists": the event is built before the lifecycle is checked, and would be built from nothing. Add a case for the two together: the thing is missing and the state is wrong.

**When nobody has said who may issue a command,** leave out its `issued_by`, and `issuer` in its cases. The validator then refuses the model, which is right: nobody can build from it by mistake. Mark the slice `NOT READY:` as well, and say there that its refused issuer still needs a case. These findings hide the later checks, so check the rest in a scratch copy outside the repo, and run the validator from its folder. There, and only there, write `{ anyone: true }` in the gaps. Delete the copy, and report both results.

**State that is not there yet,** such as a price before the quote, is an optional field, read with `or_else` or `unwrap`. Choose the fallback so that it can never make a wrong command pass.

**A date or an instant?** Use `date` when the business counts in days, `instant` when the hour matters. A limit in hours needs an instant. The language adds days only: for minutes, months or working days, let the command carry the date or moment worked out outside, and say so under "Not in the model".

## Cases

- Write the cases from the facts, not from the rules you just wrote. Otherwise they repeat your mistakes.
- For each limit that a command or aggregate refuses, write the last value that is allowed and the first that is not. A limit in a value type has no refused case: write only the allowed edge, and leave the refusal to the type.
- Cover the gaps the validator leaves. The language's section "What is not checked" lists them. Add a case for each conditional `emits`, each branch of an `if` or `match`, and, for each command, the aggregate's own refusals it can give. Give each role that a command permits a case in which it issues the command and is accepted. Where an automation reads a row, add a case without the row.
- Add no case only to show a repeat. The validator derives it from your accepted cases, so it sees only what they show. Passing does not replace the check under "Sent twice".
- Use invented ids and values.

## Usual mistakes

- **An `emits` condition that hides a refusal.** For "opening an open door changes nothing", write `when` as "not open already", not as "closed". Otherwise a door that is out of use accepts the command in silence. If a door can be open and out of use at once, only a precondition on its state refuses the command.
- **A prose rule.** A rule is an operator tree. Text belongs in `description`, where it changes nothing.
- **A rule only in a description.** If it matters, it is a rule and a case. If the language cannot say it, report it.
- **A clock.** There is no "now". Pass the date in.
- **An unquoted decimal or date.** Both are quoted strings; only whole numbers are plain.
- **A status field on an event** that repeats the state the lifecycle already gives.
- **An event without `changes`.** It is required. Write `changes: []` when the event only moves the lifecycle.
- **Changing one item of a list.** An event changes a field once, so it cannot remove an item and add the new one. Keep what changes in a second list, such as the marks given to parcels.
- **Fields nobody asked for.** Each needs a source, so each adds work.

## Validate

The validator is `scripts/validate-domain-model.py` in `combsmith/.github`. Do not copy it or the schema into the product repo.

Once a `standards/vX.Y.Z` release contains it, use that release. Until then use a checkout of `main` and name the commit in your report. While [#1893](https://github.com/combsmith/.github/pull/1893) is in review, use its branch: `main` still rejects `version`.

It needs Python 3.10 or later (check `python3 --version`), and it reads a model only from inside the working directory. So run it **from the product repo**, with a relative path to the model:

```bash
STD=/path/to/checkout/of/.github
VENV=$(mktemp -d)
python3 -m venv "$VENV"
"$VENV/bin/pip" install --require-hashes --only-binary :all: -r "$STD/scripts/domain-model-requirements.txt"
"$VENV/bin/python" "$STD/scripts/validate-domain-model.py" _bmad-output/planning-artifacts/event-model/<context>
rm -rf "$VENV"                # when you are done
```

Exit code 0 means valid. 1 lists the problems. 2 or 70 means it gave no verdict, which is never a pass. It checks in layers, so fixing one layer can reveal problems in the next: run it again until it exits 0.

## While the validator is not released

The standard asks a **reviewer** to check the model by hand and record it on the model's pull request. Running the validator from a branch helps the reviewer but does not replace the check, and you cannot be the reviewer of your own model. Prepare it:

1. Work through the points that the standard lists for the interim check.
2. Put the result of each in the pull request, with the validator's output if you ran it.
3. Say that the reviewer's check is still to be done. Stories wait for it.
