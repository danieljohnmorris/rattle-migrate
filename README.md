# `rattle-migrate`

[![CI](https://github.com/danieljohnmorris/rattle-migrate/actions/workflows/ci.yml/badge.svg)](https://github.com/danieljohnmorris/rattle-migrate/actions/workflows/ci.yml)
[![maraca proof](https://maraca.dev/badge/rattle_migrate.svg)](https://maraca.dev/#/seeds/rattle_migrate)
[![maraca score](https://maraca.dev/badge/rattle_migrate.svg?metric=score)](https://maraca.dev/#/seeds/rattle_migrate)
[![Docs](https://img.shields.io/badge/docs-rattle--migrate-0f766e)](https://danieljohnmorris.github.io/rattle-migrate/)
[![License](https://img.shields.io/badge/license-Apache--2.0-555)](LICENSE)

Pure-Rattle, zero-C versioned SQL schema migration planner with AnTT-proved ordering and checksum invariants (`★ full_spec`, 0 axioms, 0 holes).

Pairs directly with `rattle_pg`, `rattle_sqlite`, and `rattle_jobs` (plus live adapters `rattle_migrate_pg` and `rattle_migrate_sqlite`).

- **Proved invariants:** `valid_version`, `is_strictly_ascending`, `checksum_matches`, `is_pending`, `can_rollback_version`, `validate_sequence`, `current_version`, and `checksum_sql` against `specs/Lib.antt`.
- **Checksum drift detection:** rejects edited already-applied migrations with `MigrateError::ChecksumMismatch`.
- **Dry-run & live adapters:** built-in `MemoryMigrator`, `_rattle_migrations` DDL helpers, and live PostgreSQL/SQLite execution crates.

## Verify

```sh
maraca shake --brief
maraca test
maraca build
```

## License

Apache-2.0
