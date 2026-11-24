# Contributing

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/open-source-and-coding.png" width="160" alt="3D illustration of source code and open collaboration">
</p>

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

## Good first contributions

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/any-source.png" width="36" alt="Plug icon"> | **New adapter.** Map one documented API into `Card`s, record fixtures and declare attribution. |
| <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/modular.png" width="36" alt="Puzzle piece icon"> | **Card template.** Build a custom card without changing the deck engine. |
| <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/tested.png" width="36" alt="Test tube icon"> | **Docs or tests.** Fix a stale page or add a deterministic test at a public interface. |

Browse [good first issues](https://github.com/JoeyHammoth/Swipeline/issues?q=is%3Aopen+label%3A%22good+first+issue%22)
to find scoped work with the files to touch named in the issue.

Icons and illustration by [Icons8](https://icons8.com).
