---
name: LivaRava Backend Date Serialization
description: "Use when serializing a date or a time in the LivaRava API: the shape of timestamps, date-only fields and wall-clock values the API owes its clients. Counterpart of ../datetime.md."
applyTo: "**/livarava/**/*.py"
---
# Dates: what the API owes the frontend

Counterpart of [`../datetime.md`](../datetime.md) (reading and sending values) and [`../frontend/datetime.md`](../frontend/datetime.md) (the client module). Field naming: [`conventions.md`](./conventions.md).

- Serialize every timestamp in one shape, with an offset: `created`, `updated`
  and `modified` included. Mixing `...Z` with `+00:00` in one collection and
  dropping the offset entirely on neighbouring fields - as `started` and
  `finished` do today - pushes the decision onto every client, and each client
  then gets it differently wrong.
- Keep a date-only field date-only. A day is not midnight in a zone.
- Store and return UTC. Where a value is genuinely a wall clock in a place -
  an event's local start time - serve it next to the `timezone` it belongs to,
  and say so in the field's documentation, because the client cannot tell the
  two apart from the string.
