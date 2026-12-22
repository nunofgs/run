---
'run': patch
---

Throw a `TypeError` when guest code passes unsupported options, such as `timeZone` or `currency`, to `toLocaleString()`, `toLocaleDateString()`, or `toLocaleTimeString()`. Previously, they were silently ignored.
