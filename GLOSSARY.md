# About the glossary

book of words with definitions - this is specified for certain topic contextual extension of standard dictionaries

The Beskid glossary defines the words that have an exact meaning inside the
Beskid project: language terms, compiler and runtime contracts, toolchain and
release terms, documentation and service concepts. Where a general dictionary
or a general programming meaning exists, the glossary narrows it to what the
word means here.

## What the glossary is, and is not

- **Informative.** The glossary explains terms. It does not create rules. The
  only normative source is the [[Beskid standard|Beskid-standard]] in
  `openspec/specs/`. When a definition and the standard disagree, the standard
  wins and the definition is corrected.
- **Canonical vocabulary.** Code, the Book, Docs, the standard and agent notes
  use these terms with these spellings. A new name for an existing idea is a
  change to the glossary, not a local choice.
- **Current, not historical.** A page describes the term as it is now. When a
  meaning changes, the page is updated; the history is in the change log of the
  main repository.

## How it is organised

- One page per keyword, in `keywords/`. The file name is the term with spaces
  replaced by hyphens (`AOT run` → `AOT-run.md`).
- Each page starts with the term as its heading, then the definition, then a
  "See also" list of other keywords the definition mentions.
- The [[keyword index|index]] lists every keyword A to Z with the first
  sentence of its definition.

## Adding or changing a term

1. Create or edit `keywords/<Term-with-hyphens>.md` with the heading, the
   definition, and "See also" links in the form `[[Term|Term-with-hyphens]]`.
2. Add the term to the [[keyword index|index]] under its letter, with its first
   sentence.
3. If the term names behaviour a user can observe, make sure the standard
   defines that behaviour first (an OpenSpec change in the main repository).
4. Mention the change in the main repository's `CHANGELOG.md` when it lands
   with a code or standard change.

## Writing a definition

- Start with what the thing is, in one sentence that can stand alone in the
  index.
- Then give the boundaries: what it includes, what it excludes, which part of
  the project owns it.
- Name exact paths, commands and identifiers in `code`.
- No emoji. Plain, direct sentences.

## Origin

The keyword pages were split from the single `GLOSSARY.md` file in the root of
the Beskid repository on 2026-10-14. The definitions were carried over
unchanged; one duplicated entry (Playground) was merged, and repository-relative
links were turned into GitHub links.
