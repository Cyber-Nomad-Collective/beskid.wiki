# Cleanup conversion

The one explicit error conversion used only by a scoped `use` cleanup. It is a
non-generic function marked `[CleanupConversion]` with exactly one
`DisposeError` parameter and a return type exactly equal to the enclosing
callable's `Result` error type. It is not a general error coercion and never
changes postfix `?` semantics.

---

Back to the [[keyword index|index]].
