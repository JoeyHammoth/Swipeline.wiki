# Security

**Do not open a public issue for a vulnerability.** Use GitHub private
vulnerability reporting: https://github.com/JoeyHammoth/Swipeline/security/advisories/new

Full policy: `SECURITY.md` in the repository.

## Targets

| Stage | Target |
|---|---|
| Acknowledgement | 3 business days |
| Initial assessment | 7 business days |
| Critical/high fix in a published runtime package | 2–3 days after confirmation |
| Medium fix | Next regular release |

## Supply chain

- npm trusted publishing with provenance; no long-lived `NPM_TOKEN`.
- CI installs with a frozen lockfile; license policy blocks copyleft and
  source-available dependencies.
- CodeQL on PRs and weekly; Scorecard weekly; secret scanning with push protection.

## Known gap

GitHub dependency review is currently unavailable because the repository
dependency graph does not resolve (issue #27). `pnpm audit --prod --audit-level=high`
runs in CI as the interim gate.
