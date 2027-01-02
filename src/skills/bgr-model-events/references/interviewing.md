# Interviewing

For guided mode: how to get the facts for steps 1, 2 and 6 from a person who knows the business and not modeling. You do the modeling; they supply facts and correct you.

## The interview file

Keep `_bmad-output/planning-artifacts/event-model/<process>-interview.md`, beside the folders of the models. It is the only memory of the interview, so a fresh session can go on from it. Save after every answer, before you ask the next question.

```markdown
# Interview: <process>
- Sources: <the brief and other files read>
- Now: part 3, what can stop it. 12 questions asked, about 20 to go. Part 3 is not said back yet.
- Next question: <the exact question>

## Facts
| # | Fact, close to the words used | Source |
|---|---|---|
| F1 | A booking can be moved twice | brief, "Changes" |
| F2 | The office may move it a third time | answer 7 |

## Coverage
| Item | Needs | Status |
|---|---|---|
| Booking moved (event) | may it happen again | known: F1 |
| Move a booking (command) | on behalf of someone else | OPEN: ask the office manager. Holds up: moving a booking |
| Move a booking (command) | name of the refusal | assumed: no name was given, so mine |
| Move a booking (command) | how late | to ask, part 4 |

## To settle or come back to
- <a contradiction, or a topic the person jumped to>
```

Each need is **to ask**, **known** with its facts, **assumed** with a reason, or **OPEN** with who might know or decide and what it holds up. Split a row when its answers differ, and remove the old one. Name people by role, and keep personal data out.

**To resume:** read this file, its sources and any model so far. Say in two or three sentences where you were, then ask the next question. Never ask again what the file already holds. If the person leaves and will be back, bring the file up to date and stop there: write no model yet.

## What each thing needs

Read the brief first. Fill in the facts it gives, then make a coverage row for each need below that applies. Add rows when an answer brings up something new. This list is for you: never read it out.

| For each | Find out |
|---|---|
| **Statement in the brief** | Whether it is still true, unless an answer has shown it. Briefs are out of date, above all on money, on "every" and on "only" |
| **Event** | What sets it off. What is noted down. Whether it can happen again. What it makes possible, and what it ends. Whether it can be undone or corrected: by whom, until when, and what then |
| **Command** | Who may do it. Who must not, even if it is normally their job. Only their own, or anyone's. On behalf of someone else. What they have to give. Every reason to say no. What happens when an old or second copy is taken for a new one. How a technical repeat is handled you work out yourself |
| **Role** | What they do. What they may do that others may not |
| **Limit** | How big or small, how many, how long or short anything may be. The number and its unit. Whether the number itself is still allowed. What it is counted from. Who or what is exempt |
| **State** | What leads to it. What may and may not be done in it. What ends it. When it waits for someone: how long they have, and what happens when they do nothing |
| **View** | Who looks, to decide what. What it shows, and how far ahead or back. When something appears on it and when it goes |
| **Automation** | What sets it off, and after how long. When it should not happen. What if the thing has moved on by then |
| **Message from outside** | Who sends it. What marks it as the same one arriving twice. What if it is late or never comes |
| **Whole process** | Whether anyone needs the full history, and for what. What is paid, by whom, to whom and when, and whether the service itself moves or holds the money. Whether a failure could hurt someone |

## Order

Follow the business. Ask about the whole process before its details.

1. **What happens,** from the first thing to the last, money included. Then the worst that has gone wrong, or could. Ask what else goes on around it that has not been mentioned. Say the brief back here too, rule by rule, and ask what is no longer true.
2. **Who does it,** for whom, and who must not.
3. **What can stop it.**
4. **Limits and numbers,** and who is exempt.
5. **What goes wrong.** Walk the steps of part 1 again, one by one. At each step that waits for someone, ask how long they have and what happens then. Then ask what can be undone, done twice, or mixed up with an older message.
6. **What people need to see,** and whether anyone looks back at the history.
7. **What happens by itself.**

The person may jump about. Take the answer, file it where it belongs, and come back to your place. If a part shows a context that takes the simple path, stop asking about it.

## Asking

- **One question, about one thing,** in one or two short sentences, with one question mark in the whole message. "Who may do it, and when is the answer no?" is two questions.
- **Use their words,** and the names they use for things. Never say event, command, aggregate, state, role, view or slice, and never ask how something should be modeled.
- **Ask about what really happens.** "What happens when a parcel is not picked up?" gets more than "Are there any edge cases?". So does the last time something happened.
- **Offer examples only where a bare question would be unclear,** at least two that differ, and leave room for another answer: "Is that counted from the day they book, the day they pay, or something else?" Do not suggest the answer you expect.
- **Ask once for several things** when the question is the same: "Booking, moving, cancelling: can any of these be done for someone else?" Ask about the one that differs on its own.
- **Do not accept a vague word.** "Usually", "soon", "too late" and "a manager can sort it out" each hide a rule. Ask for the point where the answer becomes no, or for what the manager may do.
- **A rule is not finished until you have asked when it does not hold.** People give the rule and forget the exception. They will not tell you that you forgot to ask; the coverage list does.

**"I don't know" is a fine answer.** Ask who might, record it as OPEN, and go on. Do not press, and do not offer a number of your own.

**"There is no rule", or "that has never come up", is another answer.** It is not a "no". If the service can work without a rule, record it as assumed, "no rule known", and model none. If it cannot, as with who may do something, it needs a decision: see below. Write "no rule known" only for what you have asked.

**When nobody has a rule about who may do something,** propose the narrowest role that fits what they have told you, and ask for a decision: "Nobody has settled who may cancel a booking for someone else. I suggest only the office. If that is yours to decide, shall we make it the rule?" This is the one place where you suggest an answer.

- They accept it or name another role: it is **known**, with the source "decided in answer 31".
- It is not theirs to decide, or they will not: it is OPEN, with who could decide, and it holds up the slice. Silence, or a general "nothing wrong" when you say things back, is not a decision.
- They think a rule exists but do not know it: that is "I don't know". Make no proposal.

**Contradictions.** When an answer disagrees with the brief or an earlier answer, put both to the person at once: "The brief says two days, and you said three. Which is right?" Record both and the outcome. If they cannot say, or know of no such rule, it is OPEN. Never pick one yourself, even when one seems to be a slip.

**Keep it in proportion.** Expect 50 to 75 questions for a process with six to eight steps, and say so at the start.

- **Cover before you dig.** Ask about every step, limit, role and wait in the coverage list before you follow up on a rare case. After two answers of "no rule" about one thing, leave that thing alone.
- **Spend no question on a detail with one plain reading:** whether the limit itself is allowed, or which day a period starts. Put your reading into the example when you say the rule back. If they let it pass, it is assumed, not known.
- At the start of each part, say how far along you are, from the rows still to ask: "That is the first of seven parts; about 35 short questions to go." If the number grows, say so.
- At 40 questions, say what is left and what it holds up, and ask whether to go on now, later, or leave it open.

## Saying it back

At the end of each part, say what you now hold as plain sentences. For each rule give one example that should work and one that should be refused, at the edge where there is one:

> A booking can be moved twice; the office can move it once more. So Ana, who has moved hers twice, is refused. If she rings the office, they can move it. What did I get wrong?

Start your own readings with "I take it that". A general "nothing wrong" confirms the rules they gave, not your readings. Correct the file before you go on. Play back only what is new, in no more than about eight sentences.

## Writing, and finishing

After the seven parts, ask these two, one at a time: "What about this regularly surprises new people?" and "What do people ask you that you never know how to answer?" Then say that a few more questions may come once it is all written down.

Write the model with steps 3 to 9. The model forces choices that nobody has talked about, such as what can no longer be done once a later stage is reached. Turn each of these, each gap, and each finding of the validator that is about a fact, into a question in business words, or write it into the coverage as assumed. The report takes its assumptions from there.

**Give every refusal a source.** This is where rules get invented. Start the `description` of each refused case with the number of its fact, or with `assumed:`. Then look at what no case shows: each stage in which a command is refused because the lifecycle leaves it out, and each value a type rejects. Give each of these a fact too, or a coverage row marked assumed. If the model can do without a refusal that has no fact, take it out.

The interview is finished when nothing is to ask and either the validator passes, or its only findings are the issuers or other facts that a reported OPEN item covers (a `BLOCKED` run, as "Done when" in `SKILL.md` allows). If the validator cannot be run, the manual check in `writing-the-model.md` takes its place. It is also finished when the person stops for good. Treat each OPEN item as the gap table in `SKILL.md` says: what changes a rule is a missing fact, and its slices are `NOT READY:`. Report what is open, who might know or decide, and what it holds up.

If the person prefers to try the rules rather than read them, the explorer shows a valid model in words and lets them act as each role: `scripts/explore-domain-model.py --open <model>` in `combsmith/.github`, still in review in [#1894](https://github.com/combsmith/.github/pull/1894). That branch does not know `version` yet, so wait until both it and [#1893](https://github.com/combsmith/.github/pull/1893) have merged.

## Where this comes from

The order follows the storyline of an [event modeling](https://eventmodeling.org/posts/what-is-event-modeling/) workshop. The rules for asking avoid the interviewer mistakes listed in [a study of requirements interviews](https://arxiv.org/abs/2507.02858), such as jargon, asking for solutions, and letting vague or contradictory answers pass.
