# Swipeline wiki

Swipe-first discovery toolkit: connect any source, get a ranked and swipeable deck, keep a portable history.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/open-source-and-coding.png" width="180" alt="3D illustration of source code and open collaboration">
</p>

- **Repository:** https://github.com/JoeyHammoth/Swipeline
- **Documentation:** https://joeyhammoth.github.io/Swipeline/
- **Board:** https://github.com/users/JoeyHammoth/projects/12

## Status

Alpha: implemented, not published. Thirty-one packages at `0.4.1` cover the
engine, five bindings, the server and the CLI, and the API surface is frozen for
1.0. The versions exist in the repository and not in a registry yet, so there is
nothing to install from npm; the
[roadmap](https://joeyhammoth.github.io/Swipeline/roadmap) is the status of record.

## Why Swipeline?

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/modular.png" width="40" alt="Puzzle piece icon"> | **Modular.** Source, storage, ranking and UI are small packages behind typed interfaces. Use one, a few, or all of them. |
| <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/local-first.png" width="40" alt="Privacy lock icon"> | **Local-first.** Tier 1 keeps cards, events and profiles on the device, with no telemetry and no Swipeline servers. |
| <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/any-source.png" width="40" alt="Plug icon"> | **Any source.** Declarative mappings cover most JSON and REST APIs; a typed adapter covers the rest. |
| <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/ranking.png" width="40" alt="Bar chart icon"> | **Measurable ranking.** A synthetic-user benchmark turns "the deck got better" into a number in CI. |

## Start here

| Page | What it covers |
|---|---|
| <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/modular.png" width="24" alt=""> [[Architecture]] | Layers, invariants, and where each decision is recorded |
| <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/ranking.png" width="24" alt=""> [[Roadmap]] | Milestones with acceptance criteria |
| <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/any-source.png" width="24" alt=""> [[Adapters]] | First-party sources, the registry, and how to add one |
| <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/tested.png" width="24" alt=""> [[Contributing]] | Setup, DCO, review expectations |
| <img src="https://raw.githubusercontent.com/wiki/JoeyHammoth/Swipeline/images/local-first.png" width="24" alt=""> [[Security]] | Reporting a vulnerability, response targets |

## The short version

The event log is the source of truth; profiles are derived and rebuildable. The
engine is a framework-neutral observable store (`getSnapshot` / `subscribe` /
`dispatch`), so bindings are thin and CI fails if a non-binding package imports a
UI framework. Local-first by default: Tier 1 makes no network request the
developer did not configure.

## Build with us

Start with a source adapter, a card template, a rank stage, a binding or a docs
fix. Browse [good first issues](https://github.com/JoeyHammoth/Swipeline/issues?q=is%3Aopen+label%3A%22good+first+issue%22)
or read the [contributor guide](https://github.com/JoeyHammoth/Swipeline/blob/main/CONTRIBUTING.md).

Icons and illustration by [Icons8](https://icons8.com).
