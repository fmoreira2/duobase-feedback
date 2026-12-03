# Duobase — feedback and issues

[Duobase](https://marketplace.visualstudio.com/items?itemName=duobase.duobase) is a SQL Server and PostgreSQL client for VS Code: schema-aware autocomplete, an editable data grid that follows foreign keys, ER diagrams, schema and data compare, and Claude Code integration that opens query results in the grid.

This repository is where you can **report bugs, ask for features and share feedback**. The extension's source code is not public.

![Grid following foreign keys and editing rows](media/hero.gif)

## How to give feedback

- **Bug:** [open a bug report](../../issues/new?template=bug.yml). Include the Duobase and VS Code versions, the database (SQL Server or PostgreSQL and version) and the steps.
- **Feature or idea:** [suggest a feature](../../issues/new?template=feature.yml).
- From VS Code: run **Duobase: Send feedback or report an issue** from the Command Palette.

Please never paste passwords, connection strings or real data into an issue.

## Telemetry

Duobase sends anonymous usage data to help decide what to improve: which commands and features are used, database type, authentication mode, and ranges of time and row counts. It **never** sends SQL, data, or names of connections, servers, databases or tables. It follows the VS Code `telemetry.telemetryLevel` setting, and you can also turn it off with `duobase.telemetry.enabled`.
