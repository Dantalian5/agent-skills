# Changing reservation expiry

> Fictional inventory example.

Start with [the active hold rule](domain-knowledge.md). If a count stays low after expiry, compare the affected readers for the same item, location and instant.

| When changing | Follow this dependency | Check |
| --- | --- | --- |
| The expiry comparison | Reservation acceptance uses `availableUnits` inside the [atomic write](architecture-decision.md). | The last unit can be reserved at expiry, only once. |
| Display refresh timing | The catalog can retain an earlier count after the next hold expires. | Open the page before expiry and advance time without a stock movement. |
| Report generation | Each row must use the same report instant even if a hold expires during export. | Compare rows on either side of the cutoff using a fixed report instant. |

For a display-only issue, compare a fresh availability read with the catalog first. See [task 3](task-record.md) for pending verification.
