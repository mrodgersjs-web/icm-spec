---
name: icm-spec-rig
description: "Run spec-driven development as a staged pipeline with human review gates on top of ICM - the spec evolves alongside the code and an adversarial agent auditor detects spec drift. Use when asked to 'set up spec-driven development', 'detect spec drift', 'scaffold the ICM plugin tree', or 'add a review gate between stages'. RIG layer over andyrids/icm-spec; ships hooks that make rules refuse rather than advise."
---

# ICM Spec (RIG layer over andyrids/icm-spec)

A Claude Code plugin that runs **spec-driven development** (spec-anchored) as a staged
pipeline with human review gates, on top of ICM.

With spec-anchored development, a specification **evolves alongside the software** and
is updated to reflect the current state of the system as it changes. Adversarial agent
verification automates **spec-drift detection**.

Upstream's plugin is untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/icm-spec` (fork of `andyrids/icm-spec`, Apache-2.0)
- Upstream pinned: `78c68a8`
- Upstream plugin: `.claude-plugin/`, `skills/`, `hooks/hooks.json`,
  `agents/spec-drift-auditor.md`, `Justfile`

## The problem it names

An agent with a large context window often **reads and decides everything at once**,
causing a spec, its implementation and its record to drift inside a single session.

ICM forces these components apart. Work moves through **stages**, each with a written
contract naming what it reads, what it does and what it writes, and **between these
stages sits a human**.

The plugin supplies the folder structure, the commands that enter each stage, and hooks
that make the rules **refuse rather than simply advise**. That last part is the
difference between a convention and a gate.

## The upstream init skill

`skills/init/SKILL.md` scaffolds the ICM tree into the current repository: `AGENTS.md`,
`CONTEXT.md`, `CHANGELOG.md`, `ICM/`, `specs/`, `plans/` and `.gitignore`. Its
frontmatter sets `disable-model-invocation: true` — it is **operator-invoked**, not
model-invoked, so it will not fire on its own during a normal session.

## When to reach for it

- A project needs spec-anchored development: the spec and the code move together.
- You need human review gates between stages that actually block.
- You need spec-drift detection run adversarially, by an agent that did not write the
  spec.

## When not to

- The project has no spec to anchor to. A plain ICM workspace is enough.
- You want a rule-model checker. Use `/icm-kit-rig audit`.
- You want a non-destructive retrofit with rollback. Use `/icm-retrofit`.

## RIG gates (binding)

- **Gate-D.** Scaffolding the plugin tree inside a repo is internal and needs no gate.
  Committing, pushing, opening a PR or deploying is outward and stays
  `DRAFT_ONLY_AWAITING_MIKE` with `send_executed=false` until Mike approves the exact
  diff. Source: `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets in the repo.** Keychain names only; never print or store raw keys. The
  init skill writes a `.gitignore`; review it before the first commit. Source:
  `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  files, taken through a different path than the one that wrote them. Source:
  `~/.aside/u/0/AGENTS.md`, "Done is proven by output/path/read-back".

## RIG traps

- **Hooks refuse; they do not advise.** A hook that blocks is doing its job. Do not
  weaken the hook to make a run pass. Fix the stage contract instead.
- **`disable-model-invocation: true` on init.** The init skill will not fire on its own.
  Call it deliberately.
- **The spec-drift auditor must be adversarial.** An agent that wrote the spec cannot
  audit it. This is the same discipline as RIG's "no agent edits its own judge" and
  "no fake clean".
- **Spec-anchored means the spec changes.** If the spec never moves, the process becomes
  a lie. A run that changes code without updating the spec is not done.
- **Apache-2.0, not MIT.** Note the license difference from the other ICM repos here.

## Files

| Path | What it is |
|------|------------|
| `.claude-plugin/` | The plugin manifest and marketplace entry |
| `skills/init/SKILL.md` | The scaffold skill, operator-invoked only |
| `hooks/hooks.json` | The gates that refuse |
| `agents/spec-drift-auditor.md` | The adversarial drift auditor |
| `Justfile` | Upstream's task runner |
| `AGENTS.md`, `CLAUDE.md`, `CHANGELOG.md` | Upstream's own agent context |
| `rig/SKILL.md` | This layer |

## Terms

- **Spec-anchored** — the specification evolves alongside the software and reflects the
  current state of the system.
- **Spec drift** — the spec, its implementation and its record disagreeing.
- **Stage** — one numbered step with a written contract.
- **Review gate** — a human checkpoint between stages.
- **Hook** — a rule that refuses rather than advises.
- **Operator-invoked** — a skill that does not fire on its own.

## Limits

- The plugin targets Claude Code's plugin and hook format.
- The drift auditor is only as good as the spec it is given.
- Hooks that block will block runs. That is the design, but it needs a human who
  understands the stage contracts.
- This layer documents and installs the plugin. It does not host it; the fork is the
  source of truth for file contents.

## Sources

- `README.md` — the premise ("reads and decides everything at once, causing a spec, its
  implementation and its record to drift inside a single session"), the forced-apart
  stages with a human between them, the hooks that refuse rather than advise, the
  attribution to Van Clief & McDermott (arXiv:2603.16021)
- `skills/init/SKILL.md` — the init frontmatter and the tree it scaffolds
- `hooks/hooks.json` — the gate implementation
- `agents/spec-drift-auditor.md` — the adversarial auditor
- `LICENSE` — Apache-2.0
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Fork provenance | <https://github.com/mrodgersjs-web/icm-spec> at `78c68a8`; upstream
  <https://github.com/andyrids/icm-spec> at `78c68a8`; both Apache-2.0
