<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Linear Issues, Cycle Time, Projects and Customers in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-linear/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-linear/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-linear/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-linear?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/linear/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-linear</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Linear issue tracking as SQL, read-only, through the
[Linear GraphQL API](https://linear.app/developers/graphql): issues with their full change
history, comments, attachments and relations; teams, workflow states, labels and users;
projects, milestones, project updates, cycles, initiatives and roadmaps; customers and
customer requests; and the audit log.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/linear/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'linear' AS linear (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-linear'
);

-- The issues() result columns (binds only; create a linear secret and drop
-- LIMIT 0 for rows)
SELECT key, title, state, status, assignee, created_at
FROM linear.main.issues()
LIMIT 0;

-- The issue_history() result columns (binds only; create a linear secret
-- and drop LIMIT 0 for rows)
SELECT issue_key, created_at, from_state, to_state, actor
FROM linear.main.issue_history()
LIMIT 0;

-- Open ENG issues by priority (both predicates become one IssueFilter)
SELECT key, title, status, assignee
FROM linear.main.issues()
WHERE team_key = 'ENG' AND state = 'open'
ORDER BY priority, key;
```

## Documentation

- **[Orchard: Query Linear Issues, Cycle Time, Projects and Customers](https://query.farm/products/orchard/connectors/linear/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/linear/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (filter translation, rate limits, query validation)
make test-sql                  # test/sql/linear.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
