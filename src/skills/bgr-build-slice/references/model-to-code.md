# From the model to code and tests

## Shape

Two pure functions carry a state change:

```text
decide(issuer, state or none, command) -> events, or one named refusal
apply(state or none, event)            -> new state
```

The state is every stored event of the instance, applied in order. The handler only loads, calls `decide`, and appends.

`decide` follows the fixed order that the language gives under "How a command is decided". Keep that order: it settles which refusal the caller sees when several would fit. The first step, whether the issuer is permitted, is domain logic like the rest. Make it a small pure function of the issuer alone, which `decide` calls first. After the events are applied, check the aggregate's invariants. A broken one is a bug, so fail loudly; it is not a refusal.

Stored events are facts. When `apply` replays them, do not run the command's preconditions again: a rule may have changed since. If `apply` cannot tell the next state, because the event is unknown or no transition fits, fail loudly. A `remove` that matches nothing is not such a case: it changes nothing.

## The issuer

The issuer is one of three things: someone in a role, with an id; an automation; or a person with no role. Give it a type of its own and pass it beside the command, never as a field of it: what a caller writes in a request proves nothing.

Finding out who the issuer is belongs to an adapter at the entry point. It turns a checked identity into an issuer, or into a person with no role. The model does not say where roles are kept, or which one counts when a person holds several: take what the repo has, or list it as an assumption. Only the service's own processors and translations may create the automation issuer.

**Tests:** besides the cases, each role and kind of issuer that the command does not permit is refused, also when the instance does not exist. At the entry point, if this slice has one, a request that claims a role it does not hold is refused.

## Where each part lives

| Model | Code | Lives in |
|---|---|---|
| Value type, entity | A type that cannot hold a bad value | Shared with the aggregate |
| Event and its `changes` | A type, and a branch of `apply` | Shared with the aggregate |
| Aggregate invariants, lifecycle, refusals | Checks that every command passes through | The aggregate |
| Roles | The issuer type | Shared by the context |
| A command's `issued_by`, `requires` and `emits` | `decide` for that command | The slice |
| A command's `repeat` | `by: key`: the handler and the store. Otherwise nothing extra: `decide` already refuses the repeat or returns no event | The slice |
| `read_models` and `projections` | A pure function from row and event to a new row, or none | The slice |
| `policies`, `translations` | A pure function that returns commands | The slice |
| `queries` | A read of the projection | The slice of its read model |

Follow the repo's layout. If it has none, use one folder for each context, with a folder for each slice, one for shared code and one for adapters. The mapping from a stored to a published event belongs to the slice that emits it.

A processor issues its command through a port of its own. Join it to the other slice's handler outside both, and put the tests that run the two together there.

If a second slice needs a rule that lives in the first, move the rule to the aggregate. Do not import it or copy it.

## Cases to tests

| Slice type | Test |
|---|---|
| State change | Apply `given`, decide `when` as the `issuer`, compare the events exactly, or the refusal by name. Compare `state` too when the case gives it |
| State view | Project `given`, compare all rows |
| Automation | Project `given` if the policy reads a row, pass the `when` event to the policy, compare all commands |
| Translation | Pass `when`, compare all commands |

- Name each test after its case, so that anyone can find one from the other.
- Compare whole events with every field. A test that only checks the event's type lets a wrong value through.
- Compare a refusal by its name. "It was refused" passes for the wrong reason.
- The model has no case for a repeat. Write those tests yourself: see "Repeated commands" in [`store-and-consumers.md`](./store-and-consumers.md).
- Write the expected values by hand from the case. Do not compute them with the code under test.
- A case for a role may leave out the id, because no rule reads it. Use any invented one.
- A case you need but cannot find is a gap in the model. If the rules settle the outcome, write the test and report the missing case. If they do not, it is a question: see `BLOCKED`.

## Types that go wrong

| Model type | Care |
|---|---|
| `decimal` | Exact. Never a binary float, in code, JSON or the database. In JSON write it as a string |
| `int` | Has no size limit in the model. Choose a size that fits the declared limits, and refuse what does not fit |
| `date` | A calendar day with no time zone. Do not store it as a moment |
| `instant` | UTC, to the second |
| `id` | Opaque. Give it its own type where the language makes that cheap |

Notes where languages differ. Read only yours:

- **Go:** the standard library has no decimal type. Use whole minor units in an integer, or the repo's decimal library. An enum is not closed, so handle the unknown value.
- **TypeScript:** `number` is a float. Use `bigint` minor units or a decimal library. `Date` is a moment, not a calendar day. Types vanish at run time, so check input at the edge.
- **Python:** use `decimal.Decimal`, built from a string. `datetime.date` and `datetime.datetime` are different types, but a `datetime` is also a `date`, so check for it.
- **Rust:** the standard library has no decimal type. Enums are closed, so avoid a catch-all `_` arm: the compiler then finds each place that a new event needs.

## Event envelope

The model leaves out the fields around an event: its id, type, sequence number, timestamp, shape version and metadata. The CQRS rules list them. Add them in the handler or the store adapter, from ports for the clock and for new ids, so that the domain code stays pure. The `user_id` is the issuer's id; an automation has none.
