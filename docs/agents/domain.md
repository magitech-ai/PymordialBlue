# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root — the workspace vocabulary (Jev/System One terms, the integration seams, agent-home pattern terms). *Not yet present; will be created lazily by `/domain-modeling` when terms are resolved.*
- **`docs/adr/`** — one file per decision, `00NN-<slug>.md`, titled `# D-0XX — Title`. *Not yet present; will be created lazily when decisions are recorded.*
- **`knowledge/decision-record/decisions/`** — the Open Knowledge Format bundle mirroring the `docs/adr/` directory (one concept file per decision, `x-magitech-decision-id` frontmatter). *Not yet present; mirrors `docs/adr/` when it exists.*

If any of these files don't exist in a *different* repo you're visiting, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved. In *this* repo, the setup skill has run (D-034), so the agent configuration under `docs/agents/` exists.

## File structure

Single-context repo (most repos):

```
/
├── GLOSSARY.md                    ← to be created when vocabulary is resolved
├── docs/
│   ├── adr/                       ← to be created when decisions are recorded
│   │   ├── README.md              ← index and migration note
│   │   └── 00NN-<slug>.md         ← one file per decision (D-series)
│   └── agents/                    ← this directory: per-repo agent configuration
└── knowledge/
    └── decision-record/           ← OKF mirror of docs/adr/ (gated in sync)
```

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts D-010 (human merge gate), but worth reopening because…_

Corrections are append-only: a superseding ADR names the one it replaces and marks it superseded (see D-035 superseding the DECISIONS.md log convention, or D-032 amending D-031) — files are never rewritten in place. The same discipline applies to soul-space notes.
