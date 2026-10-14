# Descriptor domain

The native-operation domain carried by the existing syscall ABI: a nonnegative signed 32-bit file descriptor. On Linux and macOS it denotes a POSIX file descriptor; on Windows it denotes a descriptor in the supported application UCRT namespace. A source `Descriptor::Raw(i64)` is validated into this domain before narrowing. It is never a Win32 `HANDLE` or a raw pointer.

---

Back to the [[keyword index|index]].
