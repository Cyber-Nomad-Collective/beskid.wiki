# Canonical pckg implementation

The single pckg product implementation: `beskid_pckg_server` is the sole registry/backend authority and `beskid_sites/apps/pckg` is the sole web application. Shared shell and UI behavior remains imported from its canonical packages rather than copied into pckg. Proven pckg-specific behavior is copied and minimally adapted from historical sources; maintaining two active web clients is not an accepted state.

---

Back to the [[keyword index|index]].
