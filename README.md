# Waldo | Self-hosted database replication

Keep a reporting database up to date without writing a sync script. Waldo copies the tables you choose, then follows changes in the source database.

**[Replicate PostgreSQL to ClickHouse](https://getwaldo.dev/docs/quickstart/?source=postgresql&destination=clickhouse#requirements)** · [See a separate sales report example](https://getwaldo.dev/replication/postgresql-to-clickhouse/#query) · [Download Linux binaries](https://github.com/getwaldo/waldo-releases/releases/latest)

| Self-hosting | Details |
| --- | --- |
| Sources | PostgreSQL, MySQL, SQL Server, MariaDB |
| Destinations | DuckDB, ClickHouse, Redshift, BigQuery |
| Free | 1 job per installation, up to 5 tables, unlimited rows. No email or key required. |
| Company licence | [$499 once per company](https://getwaldo.dev/pricing/) for unlimited jobs and tables. |

## Install on Linux x86-64

Use a server with glibc 2.31 or newer, curl, tar and sha256sum. [Check requirements](https://getwaldo.dev/docs/installation/) or [upgrade an existing installation](https://getwaldo.dev/docs/guides/upgrade/).

Review the [installer](https://getwaldo.dev/install.sh) or [download and check the Linux archive manually](https://getwaldo.dev/download/). The GitHub source archives do not contain the Waldo binary.

```sh
curl -fsSL https://getwaldo.dev/install.sh | sh
export PATH="$HOME/.waldo-cli:$PATH"
waldo --version
waldo licence status
```

When a job fails, Waldo sends a small [error report](https://getwaldo.dev/docs/error-reports/). To turn reporting off, set `export WALDO_TELEMETRY=off` before starting the job.

## Check a correction after a restart

Start with disposable data. The [PostgreSQL to ClickHouse quickstart](https://getwaldo.dev/docs/quickstart/?source=postgresql&destination=clickhouse#requirements) walks through permissions, setup and the first copy.

1. Copy order 1 with an amount of 17.50. Replace JOB-ID with your saved job ID. Run the SELECT from `waldo status JOB-ID --details` against the ClickHouse view. Check that you see one row for that order.
2. Stop the job and check that the supervisor is inactive. Change the amount to 81.25 in PostgreSQL and commit. The copy should still show 17.50.
3. Restart the same job. After Waldo confirms a newer publication, run the same SELECT. You should see order 1 once, now at 81.25.

[Database setup](https://getwaldo.dev/docs/setup/) · [Licence terms](https://getwaldo.dev/download/terms/) · [Documentation](https://getwaldo.dev/docs/)
