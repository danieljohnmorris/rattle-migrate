# `rattle-migrate`

Pure-Rattle, zero-C versioned SQL schema migration planner with AnTT-proved ordering and checksum invariants (`full_spec`, 0 axioms, 0 holes).

Fills the **0-seed** `migrate` gap on `maraca.dev` and pairs directly with `rattle_pg`, `rattle_sqlite`, and `rattle_jobs`.

- **Proved invariants:** `valid_version`, `is_strictly_ascending`, `checksum_matches`, `is_pending`, and `can_rollback_version` against `specs/Lib.antt`.
- **Checksum drift detection:** rejects edited already-applied migrations with `MigrateError::ChecksumMismatch`.
- **Dry-run & tests:** built-in `MemoryMigrator` plus `_rattle_migrations` DDL helpers for PostgreSQL (`rattle_pg`) and SQLite (`rattle_sqlite`).

## Verify

```sh
maraca shake --brief
maraca test
maraca build
```

## License

Apache-2.0
