# Woodpecker build service

The single repository build service for beskid. A Linux Docker worker validates
trusted pushes and builds Linux targets; dedicated local-backend workers build
Windows amd64 and macOS arm64 targets for manual or version-tag requests. Each
worker produces durable, checksummed evidence but has no release-publication or
production-deployment authority.

---

Back to the [[keyword index|index]].
