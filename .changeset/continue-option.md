---
"everystate": minor
---

`-continue` keeps checking after a violation, as TLC does. Each new state that violates an invariant and each step that violates an action property is reported with its trace (the first property it breaks, in the order of the configuration), its successors are still searched, and the check ends with TLC's completion line and status 0. `-dump` then writes the whole reachable graph. With `-json` the result has a `violations` array. The search runs on one worker; `-simulate` still stops at the first violation. Before, `-continue` was ignored with a warning.
