# Correctness axis

Find behavior the diff gets wrong. Every finding carries a failure scenario: the input or state, and the wrong outcome it produces. Cover all touched components.

- Logic, bounds, off-by-one, overflow, unhandled error paths, an unhandled case in a match or switch.
- Concurrency: shared state changed outside its guard, a lock or borrow held across an await or a blocking call, blocking work on an event loop or UI thread.
- Lifetimes: a listener, subscription, timer, handle, or task left alive after its owner is gone.
- Persisted state: a format or schema change that existing data does not survive (no migration, a renamed key, a default that changes meaning).
- Boundaries: an API, schema, or message change on one side without the matching change on the other.
- Tests: a behavior change that no test pins is `hard` where the standards require tests, `judgment` elsewhere. A test that still passes with the change reverted.
