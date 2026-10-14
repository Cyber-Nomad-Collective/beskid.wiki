# Glue backend

A `Backend` trait implementation at the `CodegenInput` boundary that emits a non-CLIF artifact (Rust source, .NET project) instead of Cranelift CLIF. Backends are selected by a manifest flag, not by a new mod contract kind; the existing Cranelift path is the `CraneliftClif` backend.

---

Back to the [[keyword index|index]].
