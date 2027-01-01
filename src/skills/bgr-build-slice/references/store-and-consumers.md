# The event store, the outbox and consumers

How to meet the standard's rules under "Store: event sourcing", and the test that shows each one holds. Use the parts that this slice needs. The SQL is for Postgres, the standard's default; table names are only examples.

## Ports

| Port | Does |
|---|---|
| Event store | Load one stream in order. Append events to a stream at an expected position, or report a conflict. Read all events for a rebuild |
| Publisher | Send one published event. The broker's SDK stays in the adapter |
| Clock, id source | Give the time and new ids to the handler |
| Others | One for each outside service, named for what the domain needs, not for the product |

Each port has an in-process adapter for tests. Run the **same** set of tests against the in-process and the real adapter, or the stand-in will drift from the truth. Only tests of transactions and database rights need the real one alone.

Test against a real Postgres: a container, or a package that brings the server with it if the machine has no container runtime. If you can have neither, say which tests did not run.

## Append

```sql
CREATE TABLE event (
  event_id        uuid PRIMARY KEY,
  aggregate_type  text   NOT NULL,
  aggregate_id    text   NOT NULL,
  sequence_number bigint NOT NULL CHECK (sequence_number > 0),
  event_type      text   NOT NULL,
  schema_version  int    NOT NULL,
  "timestamp"     timestamptz NOT NULL,
  payload         jsonb  NOT NULL,
  metadata        jsonb  NOT NULL,
  CONSTRAINT event_stream_position UNIQUE (aggregate_type, aggregate_id, sequence_number)
);
```

1. Load the stream. Note the last sequence number; it is 0 when there is none.
2. Decide.
3. Insert the events at the next numbers, all in one transaction.
4. If the insert breaks `event_stream_position` (SQLSTATE `23505`, and check the constraint's name), another command got there first. Roll back, then start again at step 1 in a new transaction. Limit the number of tries, then report the conflict.

The constraint catches a position that is taken, not one beyond the end of the stream. Have the adapter refuse that too.

Decide again on every try: the answer may now be a refusal. Never retry a refusal. Give the service's database role no right to update or delete events.

**Tests:** two commands on the same stream at the same time, where one wins and the other decides again on the new state; two commands that create the same instance; a conflict that outlasts the tries; an append beyond the end; a failure between two events of one command, which must store neither.

## Repeated commands

A caller that hears nothing will send the command again. Pick one of the strategies in the CQRS rules, and do not count on the lifecycle to catch it: adding the same item twice is often allowed. With a key from the caller, claim the key in the same transaction that appends the events, with a unique constraint on the key (for example a table of keys, or a unique index on the key in `metadata`), so that two requests with the same key cannot both pass. Do not look the key up first and append afterwards: a second request can check before the first commits. On a violation, roll back and answer from the stored record. This holds for a create command too, where each request would otherwise get a new id and write its own stream. The same key with different content is a mistake by the caller: refuse it, do not answer as if it had worked. The issuer counts as content. Check that the issuer is permitted before you look for the key, or the answer tells a stranger what happened.

**Test:** the same command twice, and the same key sent at the same time (a create command too), stores its events once, and the second call gets an answer the caller can use; the same key with different content, or from another issuer, is refused.

## Publish

The event table can serve as the outbox. Keep a second table for what has been sent:

```sql
CREATE TABLE event_publication (
  event_id     uuid PRIMARY KEY REFERENCES event,
  published_at timestamptz NOT NULL
);

-- what is still to be sent
SELECT e.* FROM event e
WHERE e.event_type = ANY ($1)      -- only the types this context publishes
  AND NOT EXISTS (SELECT 1 FROM event_publication p WHERE p.event_id = e.event_id)
ORDER BY e.aggregate_type, e.aggregate_id, e.sequence_number;
```

Asking "what has no row yet" finds an event that committed late; "what comes after the last one" does not. Send first, then record. A crash in between sends the event again, which is allowed.

Adding a type to the published list later sends its whole history. Decide whether you want that; if not, record the old events as handled first.

Run one relay at a time, for example behind an advisory lock, unless consumers do not care about the order within a stream. Order by sequence number, never by time: clocks can disagree.

A published event is a contract. Map the stored event to the published shape in the adapter, so that the two can change apart.

**Tests:** stop after the commit and before the send, start again, and the event goes out; stop after the send and before the record, and it goes out twice; open a transaction, commit a later one first, run the relay, commit the first, run it again, and both have gone out.

## Consume and project

Every consumer will see repeats.

- Record what was handled **in the same transaction** as its effect. Key it as the CQRS rules say.
- Keep the record when a projection deletes its row. Otherwise a late repeat of an old event brings the row back.
- Inside the context, if an event arrives ahead of an earlier one of its stream, stop or wait. Do not skip it and do not apply it. A consumer in another context cannot do this: it sees only published types, so gaps are normal. If it needs to notice a loss, number the published events on their own.
- A projector that reads the event table must find late commits too. Ask what it has not handled yet, as the relay does, not what comes after the last position.
- When the effect is outside the database, such as sending a message, pass the event's id as the receiver's idempotency key if it takes one. If not, say that it can happen twice.

**Tests:** the same event twice gives the same rows; an insert repeated after its delete leaves no row; inside the context, a gap in a stream is not passed over; an event that commits after a later one was projected still reaches the rows.

## Rebuild

A rebuild empties the projection and its record of handled events, then reads all stored events from the start, in stream order.

Keep processors out by structure, not by a flag: the rebuild calls projections only, and has no publisher or command handler to call. Processors have their own record of handled events, which a rebuild does not touch.

Decide what happens to the live projector and to readers meanwhile. Either stop the projector and accept half-filled rows, or build into a second table and switch over when it has caught up.

**Tests:** the rebuilt rows equal the live rows; a rebuild changes nothing in the event table, the publication table or the processors' records.

## Versions of an event

The standard says which change raises `schema_version` and which needs a new event type. For every stored shape that is not the current one, write a pure function that converts it to the next, and run them in turn when reading. `apply` and the projections then see only the current shape. A context with no old shapes needs none of this yet.

**Tests:** keep a sample of each old shape as it was stored, with one that has no version, and check what it becomes. Never edit a sample.

## Personal data

Follow the choice already made.

- **By id:** the event holds the id, and the details live in a table that can be deleted from. Show that a rebuild works after the details are gone.
- **By key:** each person's fields are encrypted with their own key, kept outside the event table. Show that, with the key deleted, the event still loads and the fields read as erased.

Check what leaves by other doors too: logs, `metadata`, published events and projections.
