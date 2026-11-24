# Contributing

Full policy: `CONTRIBUTING.md` in the repository.

## Setup

```bash
git clone https://github.com/JoeyHammoth/Swipeline.git
cd Swipeline
corepack enable
pnpm install && pnpm build && pnpm test
```

Node 24+, pnpm 12 (pinned by `packageManager`). Biome lints and formats; `tsc`
typechecks in strict mode.

## Rules

- Sign off every commit (`git commit -s`); the project uses the DCO, not a CLA.
- One change per PR; squash merges keep `main` linear.
- A changeset for every user-facing change.
- Schema or public API changes start as an RFC in `rfcs/`.
- No framework imports outside binding packages (`pnpm check:boundaries`).

## Review

CI must be green (lint, types, tests, build, package lint, boundaries, licenses,
DCO, CodeQL, docs). One maintainer approval. Accessibility impact is considered in
every UI change.

Good first contributions: a source adapter, a card template, a docs fix.
