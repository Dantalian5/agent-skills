# Calculate availability when reading stock

> Fictional inventory example. Accepted for this warehouse.

## Decision

Keep physical movements and holds as the authoritative records. Calculate [available stock](domain-knowledge.md) at a supplied instant. A stored available balance would require a scheduled write for every expiry. A delayed job could leave units unavailable after a hold ends.

## Consequences

Reads must find active holds efficiently. When accepting a reservation, check availability and record the hold atomically for that item and location. Otherwise two buyers could both reserve the last unit.

Revisit this decision if measured read costs justify a separate projection. Any replacement must preserve the [expiry boundary across consumers](change-impact.md) and pass the competing reservations check in `tests/reservations`.
