# parse recovery diagnostics

Heuristic parse fallback diagnostics emitted when AST construction can still succeed after a syntax error. Shared repair primitives in `services/parse_recovery/` emit single-edit candidates (delimiters, separators, item stubs, expressions/patterns), retry parse, and emit a `parse.recovery` BSOL warning on success.

---

Back to the [[keyword index|index]].
