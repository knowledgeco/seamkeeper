# Seamkeeper

**A discipline for AI coding agents that keeps a codebase reading as a single authored work — even when it's built across many sessions, many models, and many thinking budgets.**

When an AI writes code over many sessions, something quietly breaks that most people never name. Reasoning is ephemeral; code persists. Each new session — and each new model that takes a turn — inherits only the *artifact*, never the prior author's reasoning, and reconstructs intent from the code alone. It reconstructs it subtly wrong, and the wrongness piles up as **seams**: a shift in idiom at a boundary, a knot of "just in case" defensiveness where one author didn't trust another's code, the same problem solved two ways because the second author never saw the first solve it — and the dangerous one, a latent fault-line where an implicit assumption ("this input is already validated") died with the reasoning that held it. That last kind reads as clean code, compiles, passes the happy path, and breaks on the edge nobody had budget to consider. It's a fault line, not a smell. There's nothing to point at.

A codebase like that reads like an *anthology of short stories about* a program. Seamkeeper is for making it read like the program — **Software Program V1.45**, one work, one hand.

## The idea in one line

A human coder is valuable after the fact because they *persist* — you can call them back from another team and the "why" is still alive in their head, so the code gets consulted instead of ripped out. A rotating cast of amnesiac AI sessions has no one to call back. **So make the repository itself the advisor:** put the irreducible "why" where the next reader — human or any model — can reach it.

## What it does

Two modes:

- **Authoring** — while writing or extending code, *don't create seams*. Surface contracts into types where they can't evaporate, journal the non-obvious reasoning as you go, leave honest fragments instead of buried TODOs, and re-read inherited code before building over it.
- **Audit** — while sweeping an existing codebase, *patch seams honestly*. Unify what's recoverable, harden what's analyzable (lift silent assumptions into enforced types), and **mark what's gone without fabricating it** — because the dangerous seams are dangerous precisely because their "why" was never in the artifact, and no model, however capable, reads what isn't there.

The governing rule keeps it cheap: **in-band first, the ledger is residue-only.** Carry continuity in the bones — types, names, structure — because those lines were getting written anyway and cost nothing extra. The out-of-band ledger holds *only* what the code structurally cannot say about itself, tested by one question:

> Could a future reader reconstruct this from the code in less effort than reading the note?

If yes, it doesn't get written. The result is cheaper overall *and* reads as a unified work — the elegant move and the cheap move turn out to be the same move.

## What's in here

```
seamkeeper/                 this repo — the skill folder itself
  SKILL.md                  the skill
  references/
    ledger-format.md        concrete formats: ledger entries, gap-marks,
                            fragment markers, contract-surfacing (with Rust examples)
  README.md
  LICENSE
```

## Install

**Claude Code / Claude.ai:** clone (or copy) this repo into your Claude skills directory as `seamkeeper/` — globally `~/.claude/skills/seamkeeper/`, or per-project `.claude/skills/seamkeeper/`:

```bash
git clone https://github.com/Knowledgeco/seamkeeper ~/.claude/skills/seamkeeper
```

It loads automatically and triggers on multi-session or audit work, even when you don't say "continuity" or "seams."

**Any other agent (Cursor, Windsurf, custom loops, etc.):** the discipline lives in the *repository*, not in any one model — it's model-agnostic by design, because it exists precisely *for* the case where the author rotates across models and budgets. Paste the contents of `SKILL.md` into your always-loaded convention file (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`) or system prompt. The only thing you lose is automatic triggering; the discipline is identical.

## Pairs with handoff-tracker

Seamkeeper is standalone. It also composes cleanly with its companion skill **handoff-tracker**, which governs the operator-facing decision layer *above the code* — the same fork seen from two altitudes: seamkeeper's in-code "rejected because" residue and handoff-tracker's surfaced option set describe the same choice, one in the code and one at the orchestration layer. Neither depends on the other: https://github.com/knowledgeco/handoff-tracker

## Contributing

The skill practices what it preaches — every line is meant to be load-bearing. If you extend it, run the recoverability test on your own additions: if the reader could get it from the code, leave it out. An over-grown continuity ledger becomes the fragmentation it was built to prevent.

## License

MIT — free to use, modify, fork, and redistribute, with attribution retained. See [LICENSE](LICENSE).

## About

Seamkeeper is a free offering from **KnowledgeCo Software**. It costs nothing and asks nothing — a small piece of how we think about building software that lasts.

- GitHub: [@Knowledgeco](https://github.com/Knowledgeco)
- Threads: [@Knowledgeco_sw](https://www.threads.net/@knowledgeco_sw)
