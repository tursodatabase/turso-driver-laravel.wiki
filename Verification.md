# Verification & Proof Harness

The repository ships its own verification story. Everything on this page is
reproducible by anyone with Docker and this repository.

## Test suite (Pest + PHPUnit)

- 176 tests: 170 default (against `:memory:`), 6 server-dependent
  (`MultiConnectionTest` + `LocalRemoteReplicaTest`) — run against two seeded
  `libsql-server` instances on 8081/8082 in CI.
- Data types, Query Builder, Eloquent (relationships, casts, soft deletes,
  collections), transactions, vector types, schema operations.

Run:

```bash
composer install
./vendor/bin/pest
```

Server-dependent tests are **skipped** by default; enable with:

```bash
TURSO_SQLD_AVAILABLE=true ./vendor/bin/pest
```

(A running sqld is required on `127.0.0.1:8081` and `:8082` — the CI workflow
provisions these.)

## Docker integration proof (`docker/proof/`)

A self-contained harness that builds a fresh Laravel 12 app, installs the
driver from the tree under review, and proves it — through HTTP, through a
web tier, during a real outage, and through sync — end to end.

Verified phases and their assert counts:

| Phase | Asserts | What is proven |
|---|---|---|
| `ProofRun` | 9 | Console-side: connection modes, remote-replica read/write/sync, transactions, encryption at rest, write-failure rethrow |
| `ProofHttp` | 7 | Through nginx → php-fpm: connection modes, remote read, write-failure surfaces as HTTP 500 |
| `ProofOfflineWrite` | 5 | During outage: `isOnline()` false, journal captures DDL+inserts, server sees zero unsynced writes |
| `ProofOfflineSync` | 3 | After reconnect: `sync()` drains journal, server contains exact rows |
| `proof:offline-cloud` (opt-in) | 12 | Turso Cloud flavor: bootstrap, journal, push, remote read, pushed drop |

Driver 1.6.0 with the harness inside the built image verifies: **42 console
asserts + 7 HTTP asserts + 5 outage asserts + 3 drain asserts** per run —
all green on every CI matrix leg.

Run:

```bash
docker/proof/proof.sh
```

Reports are written to `docker/proof/proof-report/` (gitignored).

## Continuous integration matrix

`.github/workflows/tests.yml`:

| Laravel | PHP | Verifies |
|---|---|---|
| 12 | 8.2, 8.3, 8.4, 8.5 | tests + sqld services (8081/8082) |
| 13 | 8.3, 8.4, 8.5 | tests + sqld services (8081/8082) |

Green on every leg as of 1.6.0.

## What is **not** proven by CI

- Turso Cloud flavor (`proof:offline-cloud` / `TursoCloudOfflineWriteTest`) —
  requires real cloud credentials; exercised manually, not in CI.
- Encryption at rest is verified inside the harness (`docker/proof/` phase
  `encryption`) but not as a standalone assertion across the test matrix.
