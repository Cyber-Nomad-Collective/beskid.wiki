# single-token deletion recovery

An error-recovery heuristic that deletes one unexpected token when the following token is accepted by the parser’s expected-set (or is otherwise a safe continuation), then continues parsing from the recovered position. In this project it is used in sync recovery for punctuation-heavy and list-like syntax to reduce spurious cascading errors.

---

Back to the [[keyword index|index]].
