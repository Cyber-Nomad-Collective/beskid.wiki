# Scoped-use acquisition

The proof that `use Type name = expression;` obtains sole lexical ownership:
either direct fresh construction or a recursively source-proven factory return
whose leaves are fresh constructions. Existing aliases, borrowed values,
unresolved/dynamic factories, and cyclic factory evidence fail closed.

---

Back to the [[keyword index|index]].
