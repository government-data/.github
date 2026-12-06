# Government Data

**A platform for an organisation's data, installed on servers the
organisation controls.** Government Data brings together the applications
that measure, process and show that data: one sign-in, one set of
permissions, one audit trail and one data lake.

## Why it exists

Organisations need to trust their data before they decide with it. Government
Data lets the people who know the data write the rules it must meet, measures
it on a schedule, shows where it fails and who must fix it, and keeps every
copy and every result inside the organisation's own installation.

- **Your data stays with you.** One installation serves one organisation, and
  no data leaves it except what the organisation exports.
- **Updates are pulled, never pushed.** Each installation fetches signed
  versions, checks the signature, backs up and applies them. Nothing reaches
  into an installation from outside.
- **Open formats.** Data and results live as open Apache Iceberg tables,
  queried with standard SQL.
- **Modular.** Each application is a module that can be added, and removed
  without losing its data.

## Applications and modules

| | What it is for |
| --- | --- |
| **Core** | Settings of the installation: sign-in, people and permissions, audit, mail, the modules installed |
| **Quality Data** | Data quality: rules, cuts that measure the data, indicators and remediation queues |
| **Orchestrator** | Schedules and tracks the platform's jobs, with its own web for flows and runs; its job runners send them to Trino |
| **Analytics** | Dashboards of the indicators, with Apache Superset |
| **Data lake** | Open tables on RustFS and Apache Iceberg, queried through Trino, with its own console |
| **Monitoring** (coming) | Logs and metrics of every machine, and alerts, with Grafana, Loki, Mimir and Alloy |
| **User guide** | Served inside every installation and published openly |

Every module requires the core: it signs people in through it, asks it what
each person may do, records in its audit trail, and shows in its apps menu
to whoever holds its permission. Modules share no code; they meet only
through the core's APIs at run time, so each one changes on its own.

## Repositories

Each repository carries the name of the application it holds; its GitHub
topics carry its purpose.

| Repository | What it holds |
| --- | --- |
| [core](https://github.com/government-data/core) | The platform's core: sign-in, permissions, audit, mail, the lake's access and the installed modules |
| [quality-data](https://github.com/government-data/quality-data) | The Quality Data module: catalog, rules, cuts, campaigns to advisors |
| [sdk](https://github.com/government-data/sdk) | Installs, configures and updates an installation and its modules from signed versions |
| [orchestrator](https://github.com/government-data/orchestrator) | Schedules and runs the platform's jobs through engine modules, Trino first |
| [trino](https://github.com/government-data/trino) | The SQL query module on Trino |
| [rustfs](https://github.com/government-data/rustfs) | The data lake module on RustFS |
| [superset](https://github.com/government-data/superset) | The analytics module on Apache Superset |
| [grafana](https://github.com/government-data/grafana) | The observability module: Grafana with Loki, Mimir and Alloy (being built) |
| [docs](https://github.com/government-data/docs) | The user guide, a static site served under `/docs` |

## Learn more

The user guide, in English and Spanish: **https://orquestador.app**
