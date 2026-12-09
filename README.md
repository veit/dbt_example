# dbt example project

This is an example project for dbt.

## Installation

```console
git clone https://github.com/veit/dbt_example.git
cd dbt_example
uv sync --frozen
uv run dbt
```

## Getting started

1. Set up your database connection in `~/.dbt/profiles.yml`.

   If you got here by running `dbt init`, you should already be good to go.

2. Run `dbt build`

## GitHub Actions

The project includes GitHub Actions for deploying dbt on push events and on a
scheduled basis.

The access data for the Oracle server is stored under Settings → Secrets and
Variables → Actions → Repository secrets in `DBT_PROFILES`.

It looks something like this:

```
dbt_example:
  target: prod
  outputs:
    prod:
      type: oracle
      account: \"{{ env_var('ORACLE_ACCOUNT') }}\"
      user: \"{{ env_var('ORACLE_USER') }}\"
      password: \"{{ env_var('ORACLE_PASSWORD') }}\"
      role: \"{{ env_var('ORACLE_ROLE') }}\"
      database: \"{{ env_var('ORACLE_DATABASE') }}\"
      warehouse: \"{{ env_var('ORACLE_WAREHOUSE') }}\"
      schema: \"{{ env_var('ORACLE KE_SCHEMA') }}\"
      threads: 4
```
