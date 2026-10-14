# Typed array growth

The single manifest-owned ABI-v5 operation that increases managed array
capacity while preserving the array's element descriptor, logical length,
initialized values, roots, and pointer barriers. Element get/set remains
direct bounds-checked ISLE lowering rather than part of this runtime call.

---

Back to the [[keyword index|index]].
