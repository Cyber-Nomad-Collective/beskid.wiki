# Keyword index

All 81 Beskid glossary keywords, A to Z. Each page defines one term.
What the glossary is and how to change it: [[GLOSSARY]].

## A

- [[ABI v5|ABI-v5]]: The direct-call native application binary interface for the rewritten Beskid compiler and runtime.
- [[AOT run|AOT-run]]: The `beskid run` workflow that resolves and analyzes a program, compiles and links a temporary native executable with the matching runtime kit, and starts that executable in a subprocess.
- [[Architecture map|Architecture-map]]: An informative, checked-in conceptual map of the Beskid compiler and its direct boundaries.
- [[AST semantic facts|AST-semantic-facts]]: Generation-scoped results computed by Salsa for expanded AST nodes, including resolution, types, signatures, call lowering, cast intent, control flow, and runtime-intrinsic authorization.
- [[Authentik|Authentik]]: The sole browser identity authority for Beskid services.

## B

- [[Beskid service licensing boundary|Beskid-service-licensing-boundary]]: The licensing boundary under which Beskid-owned programs designed to accept user requests over a network are AGPL-3.0-only, while reusable clients, protocol contracts, SDKs, templates, core-library code, and runtime components remain Apache-2.0.
- [[Beskid standard|Beskid-standard]]: The current normative requirements in `openspec/specs`.
- [[Beskid.Glue|Beskid.Glue]]: The generator/reader layer that lets Beskid integrate with multiple target languages through a common model.
- [[Bug-only GitHub synchronization|Bug-only-GitHub-synchronization]]: Tracker integration in which GitHub Issues represents public bugs and their supported status/discussion fields only.

## C

- [[Canonical pckg implementation|Canonical-pckg-implementation]]: The single pckg product implementation.
- [[Canonical UI packages|Canonical-UI-packages]]: `@beskid/ui-react` and `@beskid/beskid-ui`, sourced from `beskid_web_common`.
- [[Capability|Capability]]: An OpenSpec unit stored at `openspec/specs/<capability>/spec.md`.
- [[cargo-binstall|cargo-binstall]]: The contributor and CI bootstrap tool for Rust command-line binaries.
- [[Cleanup conversion|Cleanup-conversion]]: The one explicit error conversion used only by a scoped `use` cleanup.
- [[Cleanup region|Cleanup-region]]: The existing lexical local-root scope augmented with reverse-order scoped-use disposal obligations.
- [[CLI root command inventory|CLI-root-command-inventory]]: The 26 public root commands exposed by the pinned `beskid` Clap model.
- [[Compiler output independence|Compiler-output-independence]]: The licensing rule that running the Apache-2.0 Beskid compiler does not impose a Beskid license on input source or generated programs.
- [[Coolify target URL|Coolify-target-URL]]: The `https://<host>:<container-port>` route descriptor sent to Coolify so its proxy selects the correct Compose service port.

## D

- [[Derived external-wait capacity|Derived-external-wait-capacity]]: The scheduler invariant that grants each live valid fiber exactly one active external-wait registration.
- [[Descriptor domain|Descriptor-domain]]: The native-operation domain carried by the existing syscall ABI.
- [[Descriptor-owned native operation|Descriptor-owned-native-operation]]: An accepted syscall worker request that owns a private duplicate of its caller-supplied descriptor until the one native transfer has completed or been safely abandoned.
- [[Developer build box|Developer-build-box]]: The private NixOS-hosted, rootless Linux compiler executor used only for local development checks.
- [[Documentation coverage catalogue|Documentation-coverage-catalogue]]: The checked-in, informative list that gives each non-compiler public surface a stable machine key and maps it to one display label, Docs route, audience, source boundary, page kind, and diagram policy.
- [[Draft Context|Draft-Context]]: A revision-pinned, ordered set of Platform Spec document operations authored in the editor.
- [[Draft Context abandoned|Draft-Context-abandoned]]: Terminal status when the linked GitHub pull request closes without merge.

## F

- [[Filesystem existence tri-state|Filesystem-existence-tri-state]]: The `Core.FS.Exists` outcome model in which an existing path is `Ok(true)`, a missing path is `Ok(false)`, and an invalid input or adapter failure is a typed `FsError`.
- [[Fixed lesson tile mosaic|Fixed-lesson-tile-mosaic]]: The immutable Beskid Learn workspace arrangement derived from a lesson's declared visible tiles.

## G

- [[Global distribution version|Global-distribution-version]]: The one release identity for all externally distributed Beskid artifacts.
- [[Glue backend|Glue-backend]]: A `Backend` trait implementation at the `CodegenInput` boundary that emits a non-CLIF artifact (Rust source, .NET project) instead of Cranelift CLIF.
- [[Glue contract|Glue-contract]]: One of seven atomized, single-purpose, closed-set contracts a per-language glue mod implements.
- [[Glue contracts cutoff (0.4)|Glue-contracts-cutoff-0.4]]: The 0.4 delivery obligation for Beskid.Glue.
- [[Glue generation (0.5)|Glue-generation-0.5]]: The 0.5 delivery obligation for Beskid.Glue.
- [[Glue mod|Glue-mod]]: A Beskid package (`type = Mod`) implementing the seven glue contracts' rules (type mappings, emission templates, toolchain allowlists, stdio protocol) as Beskid data and typed AST contributions.
- [[Guided lesson step|Guided-lesson-step]]: A learner-facing unit in Beskid Learn that pairs explanatory copy with an optional editor focus range and source or command check.

## H

- [[HIR-free|HIR-free]]: The compiler invariant that no high-level intermediate representation type, lowering pass, cache, adapter, serialization, or compatibility path exists between expanded AST/Salsa facts and ISLE/CLIF code generation.
- [[Host typed tag object|Host-typed-tag-object]]: An `OpaqueHandle`-shaped, Beskid.Glue-typed handle representing one imported foreign library, used by the stdio bridge fiber to route messages.

## I

- [[Immutable graph|Immutable-graph]]: A graph whose data and structure cannot be changed through its reader interface.
- [[Immutable package coordinate|Immutable-package-coordinate]]: The identity formed by one package name and one semantic version.
- [[Informative documentation|Informative-documentation]]: Book pages, READMEs, guides, generated API documentation, archived designs, and implementation comments that explain or provide evidence for the standard but cannot redefine normative behavior.
- [[Interop.Contracts|Interop.Contracts]]: The normative language-agnostic boundary vocabulary.
- [[ISLE rule layer|ISLE-rule-layer]]: The exhaustive generated rule set that consumes typed AST shape plus AST semantic facts and emits stock CLIF.

## L

- [[Legacy alias|Legacy-alias]]: A stable `/platform-spec/**` path mapped through `openspec/catalog.json` to a canonical capability identity page.
- [[Lockfile policy|Lockfile-policy]]: The project-resolution rule selected by CLI flags.

## M

- [[Managed object allocation|Managed-object-allocation]]: The ABI-v5 operation that validates a descriptor-backed `BeskidAllocationRequest`, reserves and zeroes the requested storage, and installs the `BeskidObjectHeader` at the returned base address.
- [[mold linker|mold-linker]]: The fast ELF linker used for Beskid's Linux Rust builds through the `clang` linker driver.

## N

- [[Native runtime kit|Native-runtime-kit]]: The installed ABI-v5 target/profile directory containing `abi.json` and matching static and shared artifacts for the single hosted Beskid runtime.
- [[Node SQLite adapter|Node-SQLite-adapter]]: The service-local synchronous SQLite boundary used by Node-hosted site apps.
- [[Normative requirement|Normative-requirement]]: A named OpenSpec requirement using SHALL or MUST and one or more testable scenarios.

## O

- [[One-type-per-file module|One-type-per-file-module]]: A Foundation packaging convention where a public type such as `SyscallError` lives in its own unit whose module path ends with the type name (`Core.Syscall.SyscallError`).

## P

- [[Page kind|Page-kind]]: The frontmatter classification that defines the required structure of a technical Docs page.
- [[parse recovery diagnostics|parse-recovery-diagnostics]]: Heuristic parse fallback diagnostics emitted when AST construction can still succeed after a syntax error.
- [[Platform Spec document identity|Platform-Spec-document-identity]]: The resolver-derived catalog identity of a taxonomy domain, taxonomy area, feature specification, feature-owned article, or feature-owned decision.
- [[Platform specification|Platform-specification]]: The historical name for the separately deployed standard reader.
- [[Playground|Playground]]: The authenticated Beskid Learn workspace for trying arbitrary Beskid source with the analyzer.
- [[Product-use guide|Product-use-guide]]: An informative Docs page for an ordinary product task, such as signing in, reading Tracker, or exploring Nexus.
- [[Production verification boundary|Production-verification-boundary]]: The operational evidence boundary joining an immutable `cr.beskid-lang.org/beskid/<lane>:sha-*` image, its controlled `production` alias, Watchtower reconciliation status, and the service's public health result.
- [[Project manifest|Project-manifest]]: The single `.bproj` file that identifies one Beskid project, its source root, targets, and dependencies.
- [[Provenance catalog|Provenance-catalog]]: The deterministic `openspec/catalog.json` mapping stable capability/requirement identifiers to source hashes, legacy slugs, canonical paths, statuses, aliases, and informative document references.
- [[Provisional capability|Provisional-capability]]: An OpenSpec capability retained for discoverability and historical coverage when its migrated material contained no explicit normative claim.

## R

- [[Release platform identifier|Release-platform-identifier]]: The exact operating-system and architecture key shared by release metadata and the download UI.
- [[Ridge identity|Ridge-identity]]: The user-selected beskid logo.
- [[run_once|run_once]]: The Fibers 0.1.13 executor operation that polls at most one ready unit of work and reports `ran`, `waiting`, or `complete`.
- [[Runtime intrinsic|Runtime-intrinsic]]: A manifest-declared primitive or platform operation available only while compiling the canonical Beskid runtime under a non-forgeable trusted compiler capability.

## S

- [[Scoped-use acquisition|Scoped-use-acquisition]]: The proof that `use Type name = expression;` obtains sole lexical ownership.
- [[Semantic review|Semantic-review]]: The process of turning preserved descriptive migration text into precise, independently testable OpenSpec requirements without inventing behavior or losing source rationale.
- [[Service operating contract|Service-operating-contract]]: The verified public and local boundary for one deployed service.
- [[Service-operation guide|Service-operation-guide]]: An informative Docs page for an authorized operator.
- [[single-token deletion recovery|single-token-deletion-recovery]]: An error-recovery heuristic that deletes one unexpected token when the following token is accepted by the parser’s expected-set (or is otherwise a safe continuation), then continues parsing from the recovered position.
- [[Source provenance|Source-provenance]]: Informative text and hashes retained inside OpenSpec capabilities and `openspec/catalog.json` to explain where migrated requirements came from.
- [[Standard identity page|Standard-identity-page]]: An informative website page generated from `openspec/catalog.json` for one capability or requirement.
- [[Stdio bridge fiber|Stdio-bridge-fiber]]: A Beskid cooperative `Fiber` generated by the glue system from `[GlueImport]` attributes that proxies calls between the Beskid runtime and a foreign library over a stdio message protocol, for cases that cannot be direct FFI.

## T

- [[ToolchainProbe|ToolchainProbe]]: A fail-closed glue contract, modeled on the ABI-v5 runtime-kit validation pattern, that discovers and verifies external tools (rustc, cargo, dotnet, linkers) by exact path, sha256, version, and capability, and rejects drift before link or load.
- [[Tracker delivery relation|Tracker-delivery-relation]]: A typed Nexus edge from a Tracker entity to an OpenSpec standard identifier.
- [[Traversable graph|Traversable-graph]]: An immutable graph that remains usable for exploration.
- [[Typed array growth|Typed-array-growth]]: The single manifest-owned ABI-v5 operation that increases managed array capacity while preserving the array's element descriptor, logical length, initialized values, roots, and pointer barriers.
- [[Typed Docs annotation|Typed-Docs-annotation]]: A schema-checked record on a public technical guide that names its audience, status, authoritative source, limits, verification revision, and verification date.
- [[Typed Markdown directive|Typed-Markdown-directive]]: A readable Markdown block or link that identifies a `spec`, `book`, `nexus`, or `bug` target and can be enhanced into an embed by supported renderers while remaining understandable in generic Markdown.

## V

- [[Verified procedure|Verified-procedure]]: An informative Docs task whose commands, prerequisites, expected result, recovery path, and evidence revision match a checked repository or generated contract.

## W

- [[Woodpecker build service|Woodpecker-build-service]]: The single repository build service for beskid.
- [[word|word]]: The lowercase Beskid source primitive for an unsigned pointer-width machine value.
- [[Workspace manifest|Workspace-manifest]]: A `.bws` file that names a set of project-member directories.
