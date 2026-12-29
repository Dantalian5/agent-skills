# 3. Refresh available stock when holds expire

> Fictional inventory example. Results below are simulated.

- [x] 3.1. Confirm the [expiry boundary](domain-knowledge.md)

  Verify the count immediately before and at expiry for two locations.

  Verification: Executed the boundary and location cases in `tests/availability`. Both passed.

- [ ] 3.2. Refresh the catalog without a stock movement

  Use the cutoff verified in 3.1. Follow the [display dependency](change-impact.md) when reviewing refresh timing.

  - [x] 3.2.1. Schedule refresh at the earliest active expiry

    Verification: The two-hold case in `tests/catalog/scheduling` passed with a fixed clock.

  - [ ] 3.2.2. Verify an open page across expiry

    Context: The catalog reads time through `catalog/clock`. The scheduling check covers only the timer.

    Blocked: The integration fixture lacks a controllable clock.

    Next: Supply the test clock and confirm that the displayed count changes at expiry without reloading.
