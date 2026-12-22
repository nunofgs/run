---
'run': patch
---

Fail a run with `RUN_USER_SOURCE_ERROR` when a promise rejection is still unhandled after the source completes. Previously, `async function main() { throw new Error() } main();` completed successfully.
