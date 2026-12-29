# Inventory project map

> Fictional example. All symbols, paths and results in this collection are illustrative.

The warehouse tracks physical stock and temporary holds for each item at each location.

## Find a starting point

- Stock is on the shelf but unavailable for sale — check [availability rules](domain-knowledge.md).
- A hold expired but the displayed count is stale — trace [expiry and downstream readers](change-impact.md).
- Considering a stored balance — read [why availability is calculated](architecture-decision.md).
- Resuming work on expiry — open [task 3](task-record.md). Find other objectives by title or number.

Follow only dependencies that affect your question. Search for the named symbols if the map falls short. Check current code and tests before relying on a claim. Update the affected rule in its owning note when authorized.
