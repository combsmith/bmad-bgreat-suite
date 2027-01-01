---
name: bgr-prove-rules
description: 'Show that the tests of an event-sourced context would notice a broken rule: run mutation testing on its domain logic, settle every surviving mutant, set up the check in CI, and decide whether formal verification is called for. Use when the user says "run mutation testing", "handle the survivors", "prove the rules" or "do we need formal verification", before a context stores its first production event, or when its domain logic changes'
---

# Prove the Rules

Break the domain logic on purpose, one small change at a time, and make sure a test fails each time.

**Use it for** the domain logic of an event-sourced context, as part of a change or for the whole context. **Not for** adapters, screens or generated code, or for raising a score.

## Sources

The rules live in `combsmith/.github`. This skill says how to do the work; when the two differ, the source wins.

- **The standard:** [`standards/event-driven-services.md`](https://github.com/combsmith/.github/blob/main/standards/event-driven-services.md), section "Test: prove the rules are checked". Read it before step 1. It defines what domain logic means, what counts as a kill, and when to use which method.

Use a local checkout if you have one. If the file is not on `main`, it may still be in review: see [combsmith/.github#1878](https://github.com/combsmith/.github/pull/1878). If you cannot read it at all, stop and say so. Do not work from memory of it.

## Inputs

- **Needed:** the code, and a test suite that runs.
- **Needed:** a source for the rules. First the event model under `_bmad-output/planning-artifacts/event-model/<context>/`, then the architecture document, stories or README. Code and its tests alone show what happens, not what should.
- **Helpful:** the base branch, if only changed code is in scope.

## Two ways to run

**Guided, with a person.** Agree on the scope first. Show each survivor as the rule it breaks, in plain words, not as a diff alone. Speak in `{communication_language}` if the module is configured.

**Headless, with nobody to ask.** Do not greet, offer menus or wait. Write the tests that the stated rules support. You may also change the code in scope in two ways that keep its behaviour: remove what no rule needs, and write it more simply so that a mutant goes away or a loop must end. If nobody has said what should happen, or the code breaks a stated rule, do not choose and do not fix it here: leave it open and report it. You may propose that a mutant is equivalent or non-ending, but you cannot accept it: a reviewer does.

If you may not run commands, do steps 1 to 3 only, and say that no mutants were run.

## Steps

1. **Choose the method** with the standard's table under "Which to choose", and check that the architecture document records it. If it does not, put the text to record in your report; that does not block. Signs that formal verification is called for are listed below.
2. **List the scope.** Name each file that holds domain logic as the standard defines it, and what you left out and why. If a rule sits in a handler or an adapter, the function that holds it is in scope too; say so, and suggest moving it.
3. **Match rules to code, both ways.** For each stated rule, name the code that holds it. Mutants cannot show a rule that nobody wrote: a limit that is missing leaves nothing to break. Then look for code that no rule asks for. Last, take each command through each state, before the start and after the end included, and through each kind of issuer. Note where no rule says what happens.
4. **Check the baseline.** Run the full test suite three times. If a run fails, or the results differ, fix that first. A flaky test makes every result doubtful.
5. **Run the tool on the scope.** Read [`references/tools.md`](./references/tools.md) for the commands, and for what each tool counts that the standard does not. The first time, run on all domain logic; later, on what the standard names for a pull request.
6. **Settle every mutant that was not killed,** using the table below. Then look at what has **no** mutants: every tool has blind spots, and a full score says nothing about them. List those rules and give them the tests that the standard asks for. Then break each one by hand and check that a test fails. After the first run, also look for processes, databases and temporary files it left behind: a tool may stop its test runners without their cleanup.
7. **Run again** from a clean state until nothing is open. Then change no more code.
8. **Set up CI** if it is missing, as the standard asks: for each pull request, and on a schedule. If a run of everything takes only a few minutes, run everything in the pull request too: then you need not work out which code a changed or removed test covered. In this org, first read the sections on scheduled timing, action pinning, permissions and job naming in `standards/ci-standards.md` in `combsmith/.github`. Show that the check can fail: run it with the test of one rule removed, for a rule that the tool has mutants for. If open mutants already make it fail, show that it then names more of them. If you may not add a workflow, give the command and show the same with it.

## Settling a mutant

First say what the mutant means: "a tab could now go over its limit by one cent". Then:

| What you find | Do |
|---|---|
| The rule is known and no test checks it | Add a test for the rule, at the limit. If the model has no case for it, report that the model needs one |
| A test runs the code but checks too little | Check the whole result: every field of the event, and the refusal by name |
| The code does nothing that any rule needs | Delete the code. If that is safe only once an open question is answered, leave it and say so |
| No one has said what should happen | Leave it open and ask |
| No input can show a difference | Record it as equivalent, as below |
| The tool reports a timeout, crash or error | It is not a kill. See below |
| No test reaches it | Same as a survivor |

- Test the rule, not the mutant. A test that repeats the code's own steps kills mutants and proves nothing.
- Do not change a rule, loosen a test or narrow the scope to make a mutant go away.

**Equivalent mutants.** Before you claim one, try to write an input that tells the two apart, through every public way in. Record it where and how the standard says. "Could not find a test" is not a reason. Often the code can be made simpler so that the mutant is gone; prefer that.

**Timeouts.** Usually the mutant made a loop that never ends. Try, in this order:

1. Write the loop so that it cannot run forever, for example over a fixed range. The mutant then ends and a test can catch it.
2. Add a test that stops by itself after a fixed number of steps and fails.
3. If neither is possible, record it as non-ending, as the standard says. Do not call it equivalent, and do not raise the time limit to hide it.

If a longer time limit lets the tests finish, the limit was too short: keep the longer one.

## When formal verification is called for

Mutation testing shows that tests notice a changed line. It cannot show that the design survives every order of events. Look for:

- two commands that can race, where the loser matters;
- a process across aggregates with retries, time limits or steps that undo others;
- events that can come late, twice or out of order, where the result must still be the same;
- a service that itself moves or holds money, or that could hurt someone if it fails.

Use the standard to say whether it is needed, worth considering or not needed, and name the property to check in one sentence, such as "no payment is taken twice". This skill does not do the verification, and no skill for it exists yet. If the facts do not say whether the last sign applies, give your reading and ask. If it is needed, report it as not done. Mutation testing goes ahead either way.

## Output

- New or stronger tests, records of equivalent and non-ending mutants, and the CI check if it was missing.
- A report, in this order:
  1. **Status:** `DONE`, or `BLOCKED` when a mutant is open, a stated rule is missing or broken in the code, or a rule is unclear. Give the questions.
     Then **ready for the first production event: yes or no.** It is no while the status is `BLOCKED`, a reviewer has not accepted a recorded mutant, or a formal verification is not done that is needed, or whose need is unclear.
  2. **Scope:** files in and out, and why. **Rules:** each stated rule with its code and its test.
  3. **Runs:** tool and version, command, and counts for each outcome, before and after. List the mutants that did not compile, and the rules that the tool did not change. List the breaks made by hand apart from these.
  4. **Rules that no test checked,** in plain words, and the test that now does.
  5. **Equivalent and non-ending mutants proposed,** with reasons, for a reviewer to accept.
  6. **Still open:** survivors, and timeouts and errors that are not recorded.
  7. **Formal verification:** needed, consider, or not needed, with the reason and the property.

## Done when

- [ ] Every domain logic file is in scope, or is named with a reason.
- [ ] Every stated rule has code and a test, or is reported as missing.
- [ ] The last run was made after the last code change.
- [ ] For each file: mutants = killed + recorded as equivalent + recorded as non-ending. Mutants that do not compile are left out of the total and listed. Nothing is hidden behind a percentage, and no timeout, crash or error is counted as killed.
- [ ] Every function and limit in scope had at least one mutant that compiled, or was broken by hand.
- [ ] Each recorded mutant has a reason, and the report says that a reviewer must accept it.
- [ ] The pull request check was seen to fail when a rule's test was removed, and the report says whether CI is set up.
- [ ] The formal verification decision is stated.

A `BLOCKED` run is finished when everything that can be settled is settled, and each open point has its question.
