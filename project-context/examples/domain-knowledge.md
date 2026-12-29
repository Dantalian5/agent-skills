# Available stock

> Fictional inventory example.

A customer can reserve units at one location only if enough units remain available there. Stock held elsewhere cannot cover a shortfall.

## Counting active holds

For each item and location, subtract active holds from physical stock. A hold counts until it is released, fulfilled or reaches its expiry instant, whichever happens first. At the exact expiry instant it no longer counts.

With 10 units on hand and 3 held until 12:00 UTC, 7 are available at 11:59 UTC and 10 at noon, assuming no other changes.

## Where to check

- `inventory/availability` owns the calculation in `availableUnits`.
- `tests/availability` covers the expiry boundary and location isolation.

See [the calculation decision](architecture-decision.md) for the concurrency tradeoff. Before changing the cutoff, check [which readers depend on it](change-impact.md).
