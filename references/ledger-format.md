# Formats

Concrete formats for the four artifacts the skill produces. All of them are **minimal by construction**: omit every field that the recoverability test would delete (could a future reader reconstruct this from the code in less effort than reading the note? — if yes, cut it). These are a floor for honesty, not a quota to fill.

## Contents

1. [Where the ledger lives](#1-where-the-ledger-lives)
2. [Ledger entry format](#2-ledger-entry-format)
3. [Gap-mark format](#3-gap-mark-format)
4. [Fragment-marker convention](#4-fragment-marker-convention)
5. [Contract-surfacing patterns](#5-contract-surfacing-patterns)

---

## 1. Where the ledger lives

One append-only file at the repo root, `CONTINUITY.md`, for cross-cutting reasoning; for a large or modular codebase, a per-module `CONTINUITY.md` beside the code it explains, so a reader finds the "why" next to the "what." Append-only and chronological — never rewrite history, because a later author editing an earlier author's entry reintroduces exactly the cold-reading the ledger exists to prevent. The git history is a second, free ledger; this file holds only what a diff cannot say.

## 2. Ledger entry format

One entry per meaningful change, appended as you go (not batched at session end — incremental journaling is what makes a crash cost the last thought instead of the session). Drop any line that is empty or recoverable from the code.

```markdown
## 2026-06-12 · claude-opus-4-8 · <commit sha or short ref>
- changed: <one line + pointer to files/commit>   # a pointer, NOT a narration of the diff
- why: <only if the reason is not obvious from the code>
- rejected: <alternative considered> — <why not>
- assumes: <invariant the code relies on that lives in no type/signature>
- unfinished: <what is deliberately incomplete> — finishes when <condition>
```

A well-formed entry is often two lines. If yours is long, most of it is probably recoverable narration — cut back to residue.

**Good** (residue only):
```markdown
## 2026-06-12 · claude-opus-4-8 · a1b9f02
- changed: drive-scan now streams entries instead of collecting — src/scan.rs
- rejected: rayon parallel collect — peak memory blew up on the 2M-file test volume
- assumes: caller holds the volume lock for the whole scan; not enforced in the type yet
```

**Bad** (narrates what the diff already shows — delete it):
```markdown
## 2026-06-12 · claude-opus-4-8 · a1b9f02
- changed: I refactored scan() to take an iterator, renamed `files` to `entries`,
  added a `StreamScanner` struct with a `next()` method, and updated three call sites...
```

## 3. Gap-mark format

Used in **audit mode** when you hit a seam left by a non-participating author (a model that wasn't running this discipline, a crashed session that never wrote its entry). Record the boundary and its opacity. Do **not** reconstruct the missing intent — a guessed "why" written as fact is worse than an honest gap.

```markdown
## 2026-06-12 · GAP · src/recover.rs:140–210  (or: module `recover`)
- boundary: this block entered by an unattributed author — no ledger trail, idiom differs from surrounding code
- recoverable (what): <what the code does / what it depends on, established by analysis>
- unrecoverable (why): intent not present in the artifact; deliberately NOT reconstructed here
- risk: <latent fault if analysis reveals one, else "unknown — investigate before relying on this">
```

The value of a gap-mark is not that it answers "but why?" — it can't. It localizes the unanswerable, so the next reader investigates the right spot instead of discovering the hole mid-debugging.

## 4. Fragment-marker convention

Inline, at the site of an unfinished thing, when a run runs short of budget or scope. Richer than a bare `TODO`, so the next author inherits a fragment that knows it is one. Adapt the comment syntax to the language.

```rust
// FRAGMENT(claude-opus-4-8, 2026-06-12): encrypted-volume path is stubbed
//   done: detection + dispatch; unencrypted path is complete
//   rests-on: assumes LUKS only — BitLocker/FileVault not handled
//   finishes-when: a per-scheme header parser exists (see refs in src/crypto/mod.rs)
//   stopped-because: budget; did not want to guess header layouts
```

Never hide an unfinished core behind a wrapper that makes it look finished. The honest fragment advertises itself; the wrapped-over loose end becomes load-bearing before anyone notices it was never done.

## 5. Contract-surfacing patterns

Prefer making a precondition impossible to violate (the type system) over describing it (a comment). A comment is read by a cooperative author; a type is enforced against every author, including the amnesiac one.

**Implicit "already validated/normalized" → a newtype that can only be built by validating.** The contract now lives in the type; a function taking `NormalizedPath` cannot be handed un-normalized input.
```rust
pub struct NormalizedPath(PathBuf);

impl NormalizedPath {
    /// The ONLY constructor — normalization happens here, so the type *is* the proof.
    pub fn new(p: &Path) -> Result<Self, PathError> { /* canonicalize, reject traversal, ... */ }
    pub fn as_path(&self) -> &Path { &self.0 }
}
// fn scan(root: NormalizedPath)  →  callers literally cannot pass an un-normalized path
```

**Implicit ordering / "you must call X before Y" → type-state**, so the wrong order won't compile.
```rust
struct Scanner<S>(/* ... */, PhantomData<S>);
struct Unlocked; struct Locked;
impl Scanner<Unlocked> { fn lock(self) -> Scanner<Locked> { /* ... */ } }
impl Scanner<Locked>   { fn scan(&self) { /* only reachable after lock() */ } }
```

**When the type system genuinely can't hold it → a runtime check plus a greppable comment.** The assertion catches violations in test/debug; the comment names the contract and where it's enforced, so the next author can `grep CONTRACT:` to find every load-bearing assumption.
```rust
// CONTRACT: `entries` is sorted ascending by inode — relied upon by the dedup pass below.
// Enforced by: the BTreeMap source in collect_entries(); do not swap for a HashMap.
debug_assert!(entries.windows(2).all(|w| w[0].inode <= w[1].inode));
```

The order of preference is always: make it unrepresentable (type) → make it fail loudly (assertion) → describe it (comment). Drop to the next rung only when the one above genuinely can't hold the contract.
