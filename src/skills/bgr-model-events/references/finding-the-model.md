# Finding the model

Questions and traps for steps 1 to 6. The rules are in the standard; this is how to get there.

## Events

An event is something the business would still care about tomorrow. Test each candidate:

- **Would someone act on it, count it or dispute it?** If not, it is a detail of another event.
- **Is it a fact, or a wish?** "Customer wants a refund" is a command. "Refund granted" is an event.
- **Is it a technical step?** Saved, synced and validated are not business events.
- **Does one name hide two facts?** "Order updated" usually hides several. Name what changed.

Then look for what people forget to say:

| Ask | What it finds |
|---|---|
| What if it never happens? | Deadlines, expiry, reminders |
| Who can change their mind, and until when? | Cancelling, correcting, reopening |
| What if it happens twice? | Duplicates, and commands sent again: see "Sent twice" below. If outside input has no unique reference, a repeat looks like a second real one: ask for a reference |
| What is refused, and what is it called? | Rejections |
| What comes from outside? | External inputs and other contexts |
| What is the last thing that can happen? | Final states |

**Time.** Nothing happens because a clock says so. Something notices the time and issues a command that carries the date. Model "expires after 30 days" as a command with an `as_of` field and a rule that compares dates.

## Contexts

Signs of a boundary:

- The same word means different things. A "booking" for the front desk is not a "booking" for accounts.
- A different group sets the rules, or they change for different reasons.
- One side only needs to know that something happened, not why.

Signs there is none: a group only acts on the thing and does not set its rules, both sides must be right at the same moment, or you would be splitting by screen, team size or technology.

A model cannot refer to another context. What comes in is an external input with a translation. What goes out is a published event, which is a contract.

## Aggregates

Start from the rules, not the nouns. For each rule ask: **what must be looked at together, at one moment, to decide this?** That is the aggregate. Things that no rule ties together are separate aggregates that hold each other's ids.

**When a rule spans two aggregates,** one command cannot check both. There are three ways out, and which one is right is a business question:

1. Make the thing the rule is really about its own aggregate. "No two bookings of a room overlap" is a rule about the room's calendar, not about a booking.
2. Accept that it can be broken for a short time, and add an automation that puts it right.
3. Carry the other fact in the command, and accept that it may be out of date.

If the rule is only that something must be unique, the standard also allows a unique constraint. The language cannot express that, so report it as not in the model.

Headless: take the first when the input says the rule must never be broken. If it names the rule but not how strict it is, that is a missing fact.

**States.** Write down which events are allowed in which state. If every event is always allowed, there is no lifecycle; do not make one up.

## Who may do it

Find out for each command. People often leave it out because it seems obvious to them.

| Ask | What it finds |
|---|---|
| Who does this today, and who must not? | The roles, and the refused case |
| Any of them, or only their own? | A rule about the issuer's identity |
| May someone do it on behalf of another? | A second role, with other rules |
| Does it also happen by itself: a timer, another event, a message from outside? | An automation |
| Is it really open to everyone, strangers included? | The only reason to write `anyone` |

A role is the capacity someone acts in, not a job title or an account. How a person signs in does not belong in the model. If a rule needs more about the issuer than role and identity, such as their branch or rank, the language cannot say it: report it.

## Sent twice

Callers retry, and a retry can arrive late. The standard's table under "Repeated commands" gives the three ways to handle it. Choose for each command, once all commands of the aggregate are known:

1. Suppose the command was accepted. Go through every other command that could follow, by anyone, and the same command with other values. Could the state come to a point where the first copy, arriving now, would store an event? Look for what undoes, replaces, reopens or removes: a second "move to", a "reinstate", a "withdraw" that lets the same id be used again.
2. If it could, or you are not sure: `by: key`. That the repeat is harmless straight away proves nothing.
3. If it never could, the rules already give the answer. They refuse the repeat: `by: refusal`, with the rejection they give. They accept it and emit nothing: `by: nature`.

Do not add a rule to the business only to make a repeat safe. Use `by: key`.

A key stops a copy, not a person who acts on an old message again: that is a new command. If the business says this happens, it needs a rule of its own, such as refusing a message older than the last one acted on.

## Edges and slices

- For each event: who or what causes it, and with what information? That is the command, and who may issue it.
- For each screen, report or decision: what does it need to show? That is the read model. Trace every field back to an event. A field with no event behind it is a missing event, or a missing field on one.
- For each "when this happens, then do that": that is an automation. Say what it does when its condition is false.

A slice is the right size when it can be built, shown and accepted on its own. Order slices so that each accepted case uses only events that an earlier slice records (a refused case may use a later one), and an automation comes after the command it issues. A view may come as soon as its first event is there, and grow.

**For each automation, ask what happens if it runs before its target exists,** or after the target has moved on. Its command is then refused. Say whether that is fine or needs a retry.

**"We want the full history"** decides the path, but the stored events already hold it. Ask whether someone needs to read it. The language cannot describe a view with one row for each event, so report such a view as not in the model.

## Personal data

List each field that could identify a person. The standard gives the two ways to handle them and says the choice comes before the first stored event. Headless, model a person as an id and record that as an assumption.

Free text, such as a note, can hold anything. Model it as an id of text stored elsewhere, and say so.
