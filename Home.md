# Swipeline wiki

Swipe-first discovery toolkit: connect any source, get a ranked and swipeable deck, keep a portable history.

- **Repository:** https://github.com/JoeyHammoth/Swipeline
- **Documentation:** https://joeyhammoth.github.io/Swipeline/
- **Board:** https://github.com/users/JoeyHammoth/projects/12

## Status

Pre-alpha, M0 foundation. Schemas and repository infrastructure exist; the deck
engine lands in M1. Nothing is published to npm yet.

## Start here

| Page | What it covers |
|---|---|
| [[Architecture]] | Layers, invariants, and where each decision is recorded |
| [[Roadmap]] | Milestones with acceptance criteria |
| [[Adapters]] | First-party sources, the registry, and how to add one |
| [[Contributing]] | Setup, DCO, review expectations |
| [[Security]] | Reporting a vulnerability, response targets |

## The short version

The event log is the source of truth; profiles are derived and rebuildable. The
engine is a framework-neutral observable store (`getSnapshot` / `subscribe` /
`dispatch`), so bindings are thin and CI fails if a non-binding package imports a
UI framework. Local-first by default: Tier 1 makes no network request the
developer did not configure.
