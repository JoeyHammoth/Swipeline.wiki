# Adapters

An adapter maps one source to `Card`s. Three ways to define one:

1. **Declarative mapping** (`http-json`): URL template, pagination, field map and
   attribution. Serializable, so it can live in a shareable manifest.
2. **Adapter package**: `swipeline-adapter-<name>`, typed, fixture-tested, listed
   in `registry/adapters.json`.
3. **Custom implementation** of `SourceAdapter` for databases, GraphQL or files.

## First-party set

arXiv, Open Library, TheMealDB and TMDB (M2), plus Hacker News through the Algolia
search API — all chosen for documented terms and clear attribution requirements. The
generated catalog at <https://joeyhammoth.github.io/Swipeline/adapters/> is the list
of record; `registry/adapters.json` is what generates it.

A community adapter is listed on the same terms, with one addition: `conformance:
"passing"` needs a `conformanceEvidence` link to a run anyone can open.

## Rules

- Respect rate limits and `Retry-After`; pass the abort signal through.
- `normalize` returns `null` for unmappable rows and never throws for one row.
- Declare attribution when the source requires it.
- Record fixtures; tests never hit the network.
- No scraping undocumented endpoints.

## Registry

`registry/adapters.json` is validated by `registry/schema.json` and renders as the
docs catalog. A listing must disclose license, terms URL, rate limits, maintainers
and whether attribution is required.
