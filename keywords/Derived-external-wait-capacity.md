# Derived external-wait capacity

The scheduler invariant that grants each live valid fiber exactly one active external-wait registration. Its usable admission capacity is therefore the live-fiber capacity, rather than the number of physically allocated wait records; a second registration for the same fiber is a duplicate failure, not capacity exhaustion. See `BSP-REQ-A0D58F1B3E21`.

---

Back to the [[keyword index|index]].
