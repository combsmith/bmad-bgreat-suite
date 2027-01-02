---
name: bgr-model-events
description: 'Model a service as events before stories are written: find the events, draw bounded contexts and aggregates, choose the complex or simple path, cut slices, and write and validate the YAML event model. Use when the user says "model the events", "run event storming", "write the event model", "cut this into slices" or "is this context complex or simple", or when a design for a service that owns persistent state has no event model'
---

# Model Events

Turn a description of a business process into an event model that a program can check. One slice of the model becomes one story.

**Use it for** a service that owns persistent state. **Not for** command-line tools, desktop apps, workflows or scripts.

## Sources

The rules live in `combsmith/.github`. This skill says how to do the work; when the two differ, the source wins.

| Short name | File |
|---|---|
| the standard | [`standards/event-driven-services.md`](https://github.com/combsmith/.github/blob/main/standards/event-driven-services.md) |
| the language | [`standards/domain-model-language.md`](https://github.com/combsmith/.github/blob/main/standards/domain-model-language.md), with its schema and examples in `standards/domain-model/` |
| CQRS rules | [`docs/agents/cqrs.md`](https://github.com/combsmith/.github/blob/main/docs/agents/cqrs.md) |

Read the standard and the language before step 1; in guided mode the language can wait until the interview is done. Use a local checkout if you have one. If something is not on `main`, it may still be in review: see [combsmith/.github#1878](https://github.com/combsmith/.github/pull/1878) (standard) and [#1893](https://github.com/combsmith/.github/pull/1893) (the `version` of a model, and the rules for changing one). If you cannot read them at all, stop and say so. Do not work from memory of them.

## Inputs

- **Needed:** a description of the process: a brief, PRD, issue, or a person who knows it.
- **Helpful:** the architecture document, existing models under `_bmad-output/planning-artifacts/event-model/`, and existing code. Look for them first: most repos are not empty.

## Two ways to run

**Guided, with a person.** Interview them as [`references/interviewing.md`](./references/interviewing.md) says: one question at a time, in their words, about facts and never about modeling. It keeps a file of what is known, assumed and open, so that it can stop and resume. If that file exists, go on from it. Speak in `{communication_language}` if the module is configured.

**Headless, with nobody to ask.** Do not greet, offer menus or wait. Work from the input alone, and sort every gap into one of three lists:

| The gap | List | What to do |
|---|---|---|
| The input names the matter but not the number, limit or outcome, and the answer changes a rule: "a late fee is charged" | **Missing fact** | Never fill it in. Keep what is known, leave out the unknown part, and mark each slice it touches as not ready. The result is `BLOCKED` |
| The input has one plain reading, or you chose a name or a boundary | **Assumption** | Go on, and record it |
| The input never mentions it, but it could add a rule: "is there a limit on bookings?" | **Open question** | Model what the input says, without the extra rule, and ask. It does not block |

- **Who may issue a command is always needed.** If the input does not say, it is a missing fact, never an open question and never `anyone`. If it says who does the work, those are the roles; that nobody else may is an assumption. If an instance can belong to someone in that role, such as their own booking, and the input does not say whether they may also act on other people's, that is a missing fact too: model the role alone, mark the slice `NOT READY:` with the question, and ask. If nobody in the role owns an instance, any instance is the plain reading: list it as an assumption. [`references/writing-the-model.md`](./references/writing-the-model.md) says how to write a command whose issuer is unknown.
- **How a command handles a repeat is never a missing fact.** You work it out from the rules in step 6. If the facts do not settle it, use `by: key`, which is always safe, and list that as an assumption.
- **Start the `description` of a slice that is not ready with `NOT READY:`** and the missing fact, so that nobody builds it from the file alone. Do not add fields for the rule to come.
- **A later slice waits too** only if the answer could change an event that it uses.
- **If the input does not say where the missing rule applies,** do not guess a slice. List it as a story that cannot be modeled yet. Do the same with a report or screen that the input names without saying what it shows.
- **"The dog leaves on the last day" is the normal course, not a limit.** Model the event without a refusal, and ask about the other days as an open question.

If you may not write files, return the files in your answer, and say that the validator has not run.

## Steps

Read [`references/finding-the-model.md`](./references/finding-the-model.md) before step 1. It has the questions to settle and the traps.

1. **Collect the facts.** List every rule, limit, state, outcome and role in the input, and who may do what, each with where it came from.
2. **Storm the events.** Put them on a timeline, in the business's own words. Walk it forward for the normal course, then again for what can go wrong, run late or be undone.
3. **Draw the contexts.** Split where a word changes meaning or a different group owns the rules. Look at each context on its own; step 4 says which ones get a model.
4. **Choose the path for each context** with the standard's table. Give the facts that decided it. For a complex context, also choose how its rules will be proved, from the standard's table under "Which to choose". If the input does not say whether the service itself moves or holds money, or could hurt someone if it fails, give your reading and ask. Record both in the architecture document, or put the text to record in your report if there is none. **A simple context stops here:** it has no event model.
5. **Find the aggregates.** Group the events that share a rule which must hold at every moment. Keep each aggregate as small as its rules allow.
6. **Add the edges and cut the slices,** using the standard's slice types. For each command, find who may issue it, and whether that is for any instance or only their own. Settle how it handles being sent twice, with the check in `finding-the-model.md`. A slice that needs two commands is two slices.
7. **Write the YAML.** Read [`references/writing-the-model.md`](./references/writing-the-model.md) first. Write the context file, with its `version` set, or raised if the model existed, then one file for each slice with its cases.
8. **Validate,** and fix until it passes. Fix the model, not the message: when a case and a rule disagree, go back to the facts to see which is wrong. If the facts do not say, that is a missing fact.
9. **Read it back.** For each fact from step 1, name the rule or case that holds it, or say why the model cannot hold it. Then go the other way: for each precondition and limit, each role that is permitted or refused, and each state in which the lifecycle refuses an event, name the fact it comes from. One without a fact comes out, or is listed as an assumption.

## Output

- `_bmad-output/planning-artifacts/event-model/<context>/context.yaml` and `slices/<slice>.yaml`, for each complex context.
- In guided mode, `<process>-interview.md` beside them.
- A report, in this order:
  1. **Status:** `DONE`, or `BLOCKED` with each missing fact as a question and the slices it holds up.
  2. **Path** for each context, and why, with the choice of how to prove its rules.
  3. **Slices,** in build order, each with its type, a one-line story, and whether it is ready.
  4. **Validation:** the command, its result, and the release or commit of the validator, or "unknown" if you cannot tell. Until the validator is released, also say that the reviewer's check is still to be done.
  5. **Facts:** a table of each fact from step 1 and the rule or case that holds it.
  6. **Assumptions** and **open questions.**
  7. **Not in the model:** facts the language cannot express, such as who may see a view, and which fields are personal data.

## Done when

- [ ] Every complex context has a model, and the validator exits 0 on it. The one exception is a `BLOCKED` run whose only findings are the issuers it asks for. If the validator could not be run, the report says so and the manual check in `writing-the-model.md` is done instead.
- [ ] The `version` of each model is set, or raised as far as its changes ask. A breaking change also has a person's approval, or the report asks for it: the number is not an approval.
- [ ] Guided: every need in the interview file is known, assumed with a reason, or listed in the report as open.
- [ ] Every simple context has its decision and no model.
- [ ] Every fact from step 1 is traced to a rule or case, or is listed as missing or as not in the model.
- [ ] Every rule and number in the model comes from the input or a person. A plain reading, and a name, id or refusal that the language requires, is listed as an assumption.
- [ ] Every permission in the model comes from the input or a person.
- [ ] Every command declares its `repeat`, and the assumptions give the reason for each choice. For `by: nature` and `by: refusal`, that is why no later command can make a repeat act again.
- [ ] Each slice reads as one story.

A `BLOCKED` run is finished when all of this holds for the part that is known, and every slice that waits is marked. Ready means that no fact is missing. Stories wait for the check of the model as well.

Next: write one story for each slice, with its cases as the acceptance criteria. `bgr-build-slice` builds them.
