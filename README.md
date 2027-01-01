# `rattle-migrate`

[![CI](https://github.com/danieljohnmorris/rattle-migrate/actions/workflows/ci.yml/badge.svg)](https://github.com/danieljohnmorris/rattle-migrate/actions/workflows/ci.yml)
[![rattle_migrate proof](https://maraca.dev/badge/rattle_migrate.svg)](https://maraca.dev/#/seeds/rattle_migrate)
[![rattle_migrate score](https://maraca.dev/badge/rattle_migrate.svg?metric=score)](https://maraca.dev/#/seeds/rattle_migrate)
[![rattle_migrate_pg proof](https://maraca.dev/badge/rattle_migrate_pg.svg)](https://maraca.dev/#/seeds/rattle_migrate_pg)
[![rattle_migrate_sqlite proof](https://maraca.dev/badge/rattle_migrate_sqlite.svg)](https://maraca.dev/#/seeds/rattle_migrate_sqlite)
[![rattle_migrate_cli proof](https://maraca.dev/badge/rattle_migrate_cli.svg)](https://maraca.dev/#/seeds/rattle_migrate_cli)
[![Docs](https://img.shields.io/badge/docs-rattle--migrate-0f766e)](https://danieljohnmorris.github.io/rattle-migrate/)
[![License](https://img.shields.io/badge/license-Apache--2.0-555)](LICENSE)

Pure-Rattle, zero-C **versioned SQL schema migration planner and executor** with AnTT-proved ordering, rollback, and checksum invariants (`★ full_spec`, 0 axioms, 0 proof holes).

- **Documentation:** [danieljohnmorris.github.io/rattle-migrate](https://danieljohnmorris.github.io/rattle-migrate/)
- **Registry:** `maraca add rattle_migrate` (plus live adapters `rattle_migrate_pg` and `rattle_migrate_sqlite`)

---

## Install

```sh
maraca add rattle_migrate
# Standalone CLI binary:
maraca install rattle_migrate_cli
# Optional database adapters:
maraca add rattle_migrate_pg      # live PostgreSQL executor with pg_advisory_lock
maraca add rattle_migrate_sqlite  # pure-Rattle SQLite adapter + SQL builder
```

## Quickstart

```rust
use rattle_migrate::{MemoryMigrator, Migration, checksum_sql, valid_version};

let migrations = vec![
    Migration::new(
        1,
        "create_users",
        "CREATE TABLE users (id BIGINT PRIMARY KEY, email TEXT NOT NULL UNIQUE);",
        "DROP TABLE users;",
    ),
    Migration::new(
        2,
        "add_users_created_at",
        "ALTER TABLE users ADD COLUMN created_at BIGINT NOT NULL DEFAULT 0;",
        "ALTER TABLE users DROP COLUMN created_at;",
    ),
];

assert!(valid_version(1));
let mut migrator = MemoryMigrator::new();
let applied = migrator.migrate_up(&migrations, 1_700_000_000)?;
assert_eq!(applied.len(), 2);
assert_eq!(migrator.current_version(), 2);

// Editing an already-applied migration's SQL is caught by FNV-1a checksum verification
let expected_sum = checksum_sql(migrations[0].up_sql.as_str());
assert_eq!(migrations[0].checksum(), expected_sum);
```

---

## What Bugs Are Impossible by Construction

| Failure Class | Guarantee in `rattle-migrate` |
|---|---|
| **Out-of-Order / Duplicate Migration Versions** | Proved `valid_version` (`version > 0`) and `is_strictly_ascending` (`prev < next`) over the full migration sequence. |
| **Silent Drift on Already-Applied SQL** | Proved `checksum_matches` + `checksum_sql` (`specs.fnv1a_64`) reject edited historical migrations with `MigrateError::ChecksumMismatch`. |
| **Re-Running Applied Migrations** | Proved `is_pending` (`version > current_version`) guarantees idempotent `migrate_up`. |
| **Rolling Back Non-Tip Versions** | Proved `can_rollback_version` (`version > 0 && version == current_version`) forbids out-of-order rollbacks. |

---

## Comparison

| Capability | **`rattle-migrate`** | Rust **`sqlx migrate`** | Go **Goose** |
|---|---|---|---|
| Strictly ascending version validation | **Proved in AnTT (`★ full_spec`)** | Runtime check | Runtime check |
| Checksum drift detection | **Proved FNV-1a (`★ full_spec`)** | SHA-384 runtime | Optional |
| Dry-run in-memory verification | Built-in `MemoryMigrator` | Needs DB | Needs DB |
| Live PostgreSQL + SQLite adapters | `rattle_migrate_pg` / `rattle_migrate_sqlite` | Yes | Yes |
| Zero C dependencies | **Yes (100% pure Rattle)** | Pure Rust (PG) / C (SQLite) | Pure Go / CGo |

---

## Verify Locally

```sh
maraca shake --brief
maraca test
maraca build
```

## License

Apache-2.0
