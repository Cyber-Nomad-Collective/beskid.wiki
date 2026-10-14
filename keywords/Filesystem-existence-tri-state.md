# Filesystem existence tri-state

The `Core.FS.Exists` outcome model in which an existing path is `Ok(true)`, a
missing path is `Ok(false)`, and an invalid input or adapter failure is a typed
`FsError`. Missing and failed are never collapsed into the same boolean.

---

Back to the [[keyword index|index]].
