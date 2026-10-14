# Managed object allocation

The ABI-v5 operation that validates a descriptor-backed `BeskidAllocationRequest`, reserves and zeroes the requested storage, and installs the `BeskidObjectHeader` at the returned base address. Allocation makes the object eligible for descriptor and root-frame traversal but does not itself root the object.

---

Back to the [[keyword index|index]].
