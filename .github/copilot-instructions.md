# rsscollector repository instructions

## Maintenance requirement

Keep this file synchronized with the repository. After every code, schema,
workflow, command-line, directory-structure, or ownership change, check this
document and update any affected description in the same change before the
work is considered complete.

## Purpose and boundaries

`rsscollector` is the collector and archive publisher. It fetches RSS 2.0,
RSS 1.0/RDF, and Atom feeds, preserves raw snapshots, normalizes compact entry
revisions, enriches configured feeds, and publishes one isolated Git branch per
feed.

State and area classification belong to `groovy-sky/reviewer`, not this
repository. Do not add Laya, llama.cpp, model prompts, or classification
storage to the collector. A collector run must not depend on a model.

## Repository structure

- `cmd/rsscollector/main.go`: CLI entry point for `validate`, `run`, `status`,
  and `archive`.
- `internal/config/`: strict JSON configuration loading, feed settings, HTTP
  limits, authentication, retry, polling, and OData enrichment settings.
- `internal/fetch/`: bounded HTTP collection, conditional requests, redirect
  tracking, DNS and private-network protections, and response decoding.
- `internal/parse/`: feed parsing, entry identity, normalized dates, compact
  revision records, extensions, and plain-text extraction.
- `internal/enrich/`: configured OData content enrichment.
- `internal/runner/`: orchestration of polling, pending snapshots, retry state,
  enrichment, request budgets, and run reports.
- `internal/store/`: file-backed snapshot, entry, enrichment, and state
  persistence, including migrations.
- `internal/gitarchive/`: materialization and atomic publication of feed-only
  archive branches without checking them out in the main worktree.
- `internal/integration/`: Microsoft feed compatibility tests.
- `configs/microsoft-feeds.json`: enabled production feeds and enrichment
  configuration.
- `testdata/`: compatibility captures and reports.
- `.github/workflows/archive.yml`: three daily and manually dispatched archive
  publications; each scheduled run processes one third of the enabled feeds.
  It only builds and runs the collector.
- `.github/workflows/ci.yml`: module tidiness, vet, and race-enabled tests.

## Runtime and archive flow

1. Load and validate a strict JSON config.
2. Select enabled feeds and apply polling/retry/request budgets.
3. Fetch feed bytes with conditional validators and retain the raw body.
4. Parse entries and preserve compact, immutable revisions.
5. Optionally fetch configured provider content for entries that lack full
   feed content.
6. Save state, snapshots, indexes, locations, revisions, and enrichments.
7. In archive mode, stage `feeds/<feed-id>/` plus `.gitignore`, compare the
   resulting tree, create a commit only when changed, and atomically push all
   changed `rss/<feed-id>` branches with force-with-lease protection.

`runs/` and `collector.lock` are intentionally ignored in archive branches.

## Persistence invariants

- Entry identity is feed-scoped: GUID/Atom ID, then normalized link, then the
  documented fallback fingerprint.
- A revision hash represents the compact source record and must remain stable
  when only presentation metadata or category order changes.
- Raw snapshots are immutable and named by their SHA-256 hash.
- Each feed branch contains only `.gitignore` and paths under
  `feeds/<feed-id>/`; reject unrelated, symlinked, or unsupported paths.
- `index.json` points to the current revision. `locations/<entry-key>.json`
  points to the canonical ISO-week directory.
- Feed polling state, pending-snapshot progress, and archive entry data are
  collector concerns; model-derived state and area are not.
- Existing feed branches may contain legacy `state`, `state_revision`, `area`,
  `area_revision`, and `classification.json`. The collector removes those
  fields/files during processing so the archive returns to a collection-only
  format. Preserve unrelated index fields during this cleanup.

## Cross-repository contract

`groovy-sky/reviewer` consumes checked-out `rss/*` branches and expects:

- exactly one `feeds/<feed-id>/feed.json`;
- `weeks/<YYYY-Www>/<entry-key>/index.json`;
- `current_revision` selecting a regular
  `revisions/<revision>.json` file;
- numeric `published_at`, title, URL, summary, and optional content in the
  compact revision;
- matching enrichment data when an `enrichment.json` pointer is present.

If this storage layout or field meaning changes, update the reader in reviewer
and coordinate tests and documentation in both repositories.

## Verification

Run from the repository root:

```sh
go mod tidy
git diff --exit-code -- go.mod go.sum
go vet ./...
go test -race ./...
```

For changes to archive publishing, also validate [archive.yml](workflows/archive.yml)
and run the focused `internal/gitarchive` tests. Do not commit generated
`rsscollector` binaries or local `data/`.
