# Production verification boundary

The operational evidence boundary joining an immutable
`cr.beskid-lang.org/beskid/<lane>:sha-*` image, its controlled `production`
alias, Watchtower reconciliation status, and the service's public health result.
Repository build workers cannot start, replace, or roll back production
containers. Those actions belong to Watchtower and the production operator.

---

Back to the [[keyword index|index]].
