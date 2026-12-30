# `rattle_migrate_sqlite`

[![maraca proof](https://maraca.dev/badge/rattle_migrate_sqlite.svg)](https://maraca.dev/#/seeds/rattle_migrate_sqlite)
[![maraca score](https://maraca.dev/badge/rattle_migrate_sqlite.svg?metric=score)](https://maraca.dev/#/seeds/rattle_migrate_sqlite)

Pure-Rattle, zero-C SQLite adapter and SQL builder for [`rattle_migrate`](https://maraca.dev/#/seeds/rattle_migrate) with 100% AnTT-proved SQL escaping and DDL/query builders (`★ full_spec`, 0 axioms, 0 proof holes).

## Features

- Exact AnTT-verified SQLite literal escaping (`sqlite_escape_str`: doubles `'`, rejects embedded NUL bytes, preserves multi-byte UTF-8).
- Exact `_rattle_migrations` DDL and parameterized tracking queries (`?1..=?4`).
- Zero C dependencies, zero `unsafe`.
