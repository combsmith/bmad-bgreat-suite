---
name: bgr-build-slice
description: 'Build one slice of a validated event model, tests first: turn its cases into tests, then write the decision, handler, projection and adapters for the event store, outbox and consumers. Use when the user says "build this slice", "implement the slice", "add a projection" or "wire up the event store", or when a story points to a file under event-model/<context>/slices/'
---

# Build a Slice

Build one slice of an event model so that its cases are its tests and its events can be stored for good.

**Use it for** one slice of a context on the complex path. **Not for** simple contexts, which are CRUD behind a repository, or for changing the model, which is `bgr-model-events`.

## Sources

The rules live in `combsmith/.github`. This skill says how to do the work; when the two differ, the source wins.

| Short name | File |
|---|---|
| the standard | [`standards/event-driven-services.md`](https://github.com/combsmith/.github/blob/main/standards/event-driven-services.md) |
| CQRS rules | [`docs/agents/cqrs.md`](https://github.com/combsmith/.github/blob/main/docs/agents/cqrs.md) |
| the language | [`standards/domain-model-language.md`](https://github.com/combsmith/.github/blob/main/standards/domain-model-language.md): what each part of the model means |

Read the first two before step 1, and the language's sections on how a command is decided, who may issue it, what happens when it is sent twice, and the parts that your slice type uses. Use a local checkout if you have one. If a file is not on `main`, it may still be in review: see [combsmith/.github#1878](https://github.com/combsmith/.github/pull/1878) (standard) and [#1879](https://github.com/combsmith/.github/pull/1879) (language). If you cannot read them at all, stop and say so. Do not work from memory of them.

## Inputs

- **Needed:** the model's `context.yaml`, the slice file, and the repo that builds the service.
- **Helpful:** the architecture document, and the repo's own AGENTS.md for its layout, test command and language.

## Before you start

Stop and report `BLOCKED` if one of these fails. Do not work around it.

- [ ] The model is valid: the validator exits 0, and, until the validator is released, the pull request also records the reviewer's check that the standard asks for. A passing branch validator alone is not enough.
- [ ] The slice is ready: its `description` does not start with `NOT READY:`.
- [ ] Every event the slice uses is declared in the model. The slices that emit the others need not be built yet: this slice needs only the shared code for those events.
- [ ] If the slice stores an event about a person, the choice between an id and encryption is made.
- [ ] The system of record can commit a state change and an outbox row together.

## Two ways to run

**Guided, with a person.** Show the plan from step 1 and agree on it before you write code. Show the failing tests, then the finished slice. Speak in `{communication_language}` if the module is configured.

**Headless, with nobody to ask.** Do not greet, offer menus or wait. Decide technical choices yourself, in line with what the repo already does, and list them as assumptions. A missing domain fact, a case that disagrees with a rule, or a command for which the rules give no valid outcome is not yours to settle: stop, and report `BLOCKED` with the question.

## Steps

1. **Look, then plan.** Find what exists: the event store port, the aggregate, other slices, the test runner. Then list the files you will add in the slice's folder, the shared files you will touch and why, and the test for each case. Build shared parts only as far as this slice needs them.
2. **Write the case tests.** One test for each case, with the case's name. Read [`references/model-to-code.md`](./references/model-to-code.md) for how each part of the model maps to code and tests. Run them, and check that each fails because the behaviour is missing, not because of a typo. Make the stubs throw, here and in the later steps: an empty stub passes a case that expects nothing. Give them one fixed message, so that no test passes on the text of the error.
3. **Write the domain code:** pure functions that decide and that apply events. No clock, store, network or random source. Stop when the case tests pass.
4. **Write the handler or projector** against ports, with in-process adapters in the tests.
5. **Write the adapters this slice needs.** Read [`references/store-and-consumers.md`](./references/store-and-consumers.md) before you touch the event store, the outbox, a consumer or an event's shape. It lists the test each part needs. Write that test first. Test shared code for what no case reaches: a broken invariant, and a stored history that cannot be.
6. **Check the boundaries.** Look at the imports: domain and application code use no cloud SDK, database driver or framework, and no file in the slice imports another slice.
7. **Run the repo's full checks,** then prove the domain logic with `bgr-prove-rules`.

What each slice type needs:

| Type | Domain code | Around it |
|---|---|---|
| State change | Decide, starting with who may issue the command, and apply its events | Handler, append with a conflict check, and the command's `repeat` |
| State view | The projection | Projector, query, rebuild |
| Automation | The policy: event and row in, command or nothing out | Processor that issues as an automation and does not run in a rebuild |
| Translation | External input in, command out | Input adapter that checks the input and drops repeats |

## Output

- The slice's folder with its code and tests, and the shared parts it needed.
- A report, in this order:
  1. **Status:** `DONE`, or `BLOCKED` with the questions.
  2. **Cases:** a table of each case and its test, with the result.
  3. **Shared code touched,** and why.
  4. **Adapter tests** run, and against what. Say plainly if a test ran against a stand-in and not the real store.
  5. **Assumptions.**
  6. **Not done:** anything the slice will need before production, such as a broker adapter, an entry point with the adapter that finds out who the issuer is, or the process that runs the relay. For a view, also who may read it: the model cannot say.

## Done when

- [ ] Every case in the slice file has a passing test with the same name.
- [ ] Each test was seen to fail before the code existed. For a database right or constraint, or the rule that stops a repeat, take it away on purpose to see that.
- [ ] Every test that `store-and-consumers.md` asks for, for the parts this slice has, passes against the real kind of store. For a broker that is not chosen yet, a publisher that records is enough, and the report says so.
- [ ] The import check in step 6 finds nothing.
- [ ] The repo's full checks pass.
- [ ] The model is unchanged, or the change went through `bgr-model-events` first.

Next: `bgr-prove-rules`. The context's first production event waits for it.
