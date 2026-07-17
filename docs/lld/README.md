# Low-Level Designs (LLD)

Per-component low-level design documents for the personal assistant project.
Each LLD is a small, self-contained document under the parent HLD-00 System
Overview. New component LLDs are added to this directory and registered in
the index below.

## Conventions

- Filename: `LLD-<NN>-<kebab-case-title>.md`
- Every document carries a front table with Document ID, Parent, Version,
  Status, Date, and Scope.
- Contract/schema evolution is additive-only (see LLD-00 DR 1.1); breaking
  changes require a new model class and a `SCHEMA_MAJOR` bump.
- Per-component Alembic revisions append linearly after `0001_initial`
  (never edit `0001_initial`).

## Index

| ID | Document | Phase | Status |
|---|---|---|---|
| LLD-00 | [System Integration Foundation](LLD-00-system-integration-foundation.md) | 0 | Draft for implementation |
