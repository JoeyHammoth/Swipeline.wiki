# Architecture

```
bindings (element, react, react-native, vue, svelte)
  gestures (vanilla pointer/keyboard)
    core (DeckStore, outbox, undo)
      rank (stages + pipeline)
        data (adapters, stores, embed, vector, sinks)
          optional server (Hono + SQLite/Postgres)
```

Each layer depends only on the layers below it. `core` has one runtime dependency
(Zod); UI frameworks appear only in binding packages.

## Invariants

1. The append-only event log is the source of truth; profiles are derived.
2. Card ids are `${sourceId}:${externalId}`; event ids are ULIDs.
3. Append is idempotent by event id; undo is a compensating event.
4. No import-time work; no `window`/`document` outside `gestures` and bindings.
5. Snapshots are immutable and referentially stable.
6. Tier 1 makes no network request the developer did not configure.
7. Every action has a button and a keyboard path; motion respects reduced motion.

## Where decisions live

- Contracts: `docs/architecture/contracts.md`
- Overview and failure modes: `docs/architecture/overview.md`
- Decision records: `docs/adr/` (17 ADRs covering monorepo shape, schema strategy,
  event sourcing, the DeckStore contract, vector search, licensing, toolchain,
  repo ownership, the Web Component as reference binding, the public API freeze and
  the versioned docs archive)
- Open questions: `docs/decisions/open-questions.md`

## Repo layout

`packages/` holds one package per seam — 31 of them, from `core` and `rank`
through the adapters, stores, server, CLI and the five bindings. `examples/`,
`templates/`, `registry/` and `rfcs/` are described in their own READMEs.
