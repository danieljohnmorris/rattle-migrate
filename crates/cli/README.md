# `rattle_migrate_cli`

[![maraca proof](https://maraca.dev/badge/rattle_migrate_cli.svg)](https://maraca.dev/#/seeds/rattle_migrate_cli)
[![maraca score](https://maraca.dev/badge/rattle_migrate_cli.svg?metric=score)](https://maraca.dev/#/seeds/rattle_migrate_cli)

Standalone zero-C, AnTT-proved (`★ full_spec`) SQL migration checksum & schema DDL CLI for [`rattle-migrate`](https://github.com/danieljohnmorris/rattle-migrate).

## Install & Use

```sh
maraca install rattle_migrate_cli
rattle-migrate-cli schema postgres
rattle-migrate-cli checksum "CREATE TABLE users (id BIGINT PRIMARY KEY);"
rattle-migrate-cli check-version 1
```
