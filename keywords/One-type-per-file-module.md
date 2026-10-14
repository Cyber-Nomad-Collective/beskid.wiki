# One-type-per-file module

A Foundation packaging convention where a public type such as `SyscallError` lives in its own unit whose module path ends with the type name (`Core.Syscall.SyscallError`). Qualified type references therefore name both the module and the type; semantic facts must resolve the type via the assembly module registry when ordinary parent-module lookup misses.

---

Back to the [[keyword index|index]].
