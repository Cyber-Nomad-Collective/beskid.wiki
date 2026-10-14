# Descriptor-owned native operation

An accepted syscall worker request that owns a private duplicate of its caller-supplied descriptor until the one native transfer has completed or been safely abandoned. It never changes or closes the caller's descriptor, and cancellation does not release the duplicate while the worker can still use it.

---

Back to the [[keyword index|index]].
