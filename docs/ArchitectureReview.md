# Architecture and Design Review

**Date:** 28 November 2026
**Baseline:** [`25032e7`](https://github.com/Ceesaxp/autonomous-content-service/commit/25032e70e1ea56eaaa94463e866698cc5117786a) on `master`
**Scope:** system architecture and design. This is not a line-by-line code review and not a smart-contract audit.

## Summary

The repository describes an autonomous company: content, decisions, finance, HR, legal, risk, DAO governance, and a self-improvement loop, coordinated by an API gateway, Redis, Consul, and Temporal.

What actually runs is a content-creation pipeline embedded in a process named `api-gateway`, plus several sibling processes that share one Postgres database and do not call each other. Event handlers log and return. The Solidity treasury is not on the Go runtime path. The generation pipeline itself is a reasonable stage machine, but it executes inside an HTTP request whose write timeout is shorter than a single model call.

The highest-leverage change is to collapse back to one deployable, make content generation a durable job, and keep one event model. HR, legal, DAO, and the chain should stay out of that loop until a piece of content can be created, reviewed, and invoiced across a process restart.

Rough size at this baseline: about 81,000 lines of Go, about 3,000 lines of Solidity, five `*_test.go` files, and no CI workflow.

## Intended architecture

[docs/Architecture.md](Architecture.md) and [docs/ServiceOrchestration.md](ServiceOrchestration.md) specify:

- A loop of observe, decide, execute, get paid, and learn.
- Platform services: Postgres, Redis Streams, Consul, Prometheus, Grafana, a custom API gateway, and Temporal.
- Eight business services, each with its own port, talking REST through the gateway and asynchronously over Redis.

Docker Compose instead of Kubernetes is the right call for a single-tenant studio. The orchestration doc's argument for that is sound. The implementation then adds Consul, a gateway that does not route, and eight deployables over one database, which recreates the operational surface Compose was meant to avoid.

[docs/audit/Audit_ServiceOrchestratiopn.md](audit/Audit_ServiceOrchestratiopn.md) already records the Compose drift (no Temporal, no prod or test override, port and file mismatches). This review covers the design those files implement, not only the diff against that doc.

## What actually runs

```text
client
  --> api-gateway process
        embeds content pipeline + risk service
        --> OpenAI over HTTPS
        --> shared Postgres

content-service (parallel process, same pipeline, different URL and auth)
decision / financial / hr / legal / governance / risk / self-improvement
  --> same Postgres
  --> Redis Streams
        --> handlers that log and return

Solidity treasury  (not called by the Go services)
```

There is no reverse proxy. `CONTENT_SERVICE_URL` and the other service URLs in `docker/docker-compose.microservices.yml` are not read by `src/cmd/api-gateway/main.go`.

## Findings

### 1. The gateway is not a gateway

`src/cmd/api-gateway/main.go` constructs repositories, the OpenAI client, the content pipeline, and the risk service in-process. Onboarding, dashboard, and self-improvement handlers are passed as `nil`.

`src/main.go` is a third entrypoint. It `exec`s `go run` on a `cmd` package. The Dockerfiles do not use it. They build `src/cmd/<service>` directly.

Consequence: the process on port 8080 is a second monolith that duplicates `content-service`, not an edge that routes, authenticates, and limits.

### 2. Content generation cannot finish on the request path

`ContentPipeline.CreateContent` (`src/services/content_creation/pipeline.go`) is a synchronous state machine: research, outline, draft, edit, quality check, finalize. Each stage calls the LLM and writes the row. That shape is worth keeping.

`ContentHandler.CreateContent` runs that function on the request goroutine and writes the HTTP response only when it returns. The gateway server sets `WriteTimeout` to 15 seconds. The OpenAI client timeout is 30 seconds. Each stage defaults to 60 seconds, and there are five stages plus a quality pass. The server closes the response before a post exists. There is no job id, no status poll, and no worker.

Related defects in the same path:

- **Quality is not a gate.** A failed plagiarism or fact check is printed and the pipeline continues. [src/domain/model.md](../src/domain/model.md) says content must pass both.
- **Short drafts abort the job.** `Content.UpdateContent` enforces minimum word counts on every version, including the first draft (500 for a blog post, 800 for a technical article). A short model response fails validation after the expensive calls.
- **Stage retries leak deadlines.** `defer cancel()` sits inside the retry loop in `executeStage`, so the timeout context is not released until the function returns.
- **Context is process memory.** `InMemoryContextManager` is lost on restart and is invisible to a second replica.
- **Progress events are unbounded goroutines** into `EventRepository`, which is a different store from Redis. A crash between the content update and the save drops the event. This is not a transactional outbox.
- **`OpenAIClient` panics** on `GenerateText`, `GenerateOptions`, and `AnalyzeRisksBenefits`. Those methods exist so the content package's client can satisfy the decision engine's `LLMClient`. The content package imports `decision_making` to make that possible. The dependency points the wrong way.

`src/services/content_creation/interfaces.go` defines the LLM, search, and quality ports and also implements them. Several implementations are string heuristics. The plagiarism detector says so in its own comments. Those fakes should not be the default while plagiarism checking defaults to on.

### 3. Service boundaries do not exist

Every service opens the `contentservice` database and imports `src/infrastructure/database`. Repository interfaces are per aggregate, which is the right cut. The implementations are a shared kernel. HR and legal repositories are large stubs that return `ErrNotImplemented`. Risk, content, and decisions can write the same tables.

That is a distributed monolith: separate deploy units without ownership. Adding Consul does not create a boundary. A boundary is a schema, an API, and a failure mode you can name.

Ports in `docs/ServiceOrchestration.md` do not match Compose. The doc lists HR on 8083 and financial on 8084. Compose runs financial on 8083 and HR on 8085.

### 4. Two event systems, and neither drives the loop

| Model | Where | Transport |
|---|---|---|
| Typed domain events | `src/domain/events` | `EventRepository` (Postgres) |
| Stringly stream events | `src/pkg/events` | Redis Streams |

The pipeline records domain events. Redis handlers in `src/pkg/events/handlers.go` parse the payload, log, and return. The bodies for project created, client onboarded, payments, risk, and governance are `TODO` comments.

Temporal is specified as the workflow engine and is absent from every Compose file. A content job does not need Temporal yet. It needs a row and a worker. Add a workflow engine when a process has a human wait, a timer, and a compensating action.

Identity is also split. Content and project IDs are `uuid.UUID`. Decision IDs are strings. Financial event amounts are `float64`. Services that are supposed to trade with each other do not share an identity type or a money type.

### 5. The stack does not boot the way the docs say

- **Go toolchain.** `go.mod` requires Go 1.23.8. `docker/services/*/Dockerfile` builds with `golang:1.21-alpine`. Those images will not compile this module.
- **Migrations are a no-op.** `database.RunMigrations` prints a line and returns nil.
- **Init SQL will not include the other schemas.** `src/infrastructure/database/schema.sql` starts with `\i legal_schema.sql` and `\i governance_schema.sql`. The Postgres image runs those scripts from a working directory that is not the script directory, so the includes fail and later objects never load.
- **Config is three mechanisms.** `src/config`, `src/pkg/config`, and Compose environment variables. `CLAUDE.md` still documents a single `content-service` binary and `psql < schema.sql`.
- **Four Compose stories.** `docker-compose.yml`, `docker-compose.simple.yml`, `docker-compose.dev.yml`, and `docker-compose.microservices.yml`. The microservices file is the ambitious one, and it still uses dev defaults (`postgres/postgres`, Grafana `admin`, Consul `agent -dev`). There is no prod overlay and no test override. The orchestration doc links to files that are not in the tree.

### 6. The same handler is mounted as two incompatible APIs

| Surface | Route | Auth |
|---|---|---|
| Gateway | `POST /api/v1/projects/{projectId}/content` | none |
| Content service | `POST /api/projects/{project_id}/content` | service token or JWT, via `ServiceBootstrap` |

`CreateContent` reads `vars["projectId"]`. The content-service route therefore fails UUID parsing. A client that can reach port 8080 can create content with no credentials. A client that follows the service URL cannot, and the path variable name is wrong anyway.

`pkg/service/bootstrap.go` is a usable service frame (recovery, request id, metrics, health, graceful shutdown). The gateway does not use it. The other services do, and then nothing calls them.

### 7. The dependency order is inverted

The product that can work is a content studio: client, project, a durable generation job, a review gate, an invoice.

What was built around that, from closest to the loop to furthest:

| Area | Intent | Reality |
|---|---|---|
| Content pipeline | Multi-stage LLM studio | Real control flow, synchronous HTTP, weak QA |
| Onboarding | Brand and audience extraction | Service exists, gateway does not mount it |
| Pricing, Stripe, crypto | Billing | Processors exist, not on the content path |
| Decision engine | Policy, ethics, impact | Scoring loop is real. Nothing in content creation calls it. Its LLM client panics |
| Risk | Per-domain analyzers | Large service. Several HTTP methods are unimplemented. Checks are labeled simplified |
| Self-improvement | Change prompts from outcomes | `main` passes nil repositories |
| HR, legal, DAO | Hire, contract, vote | Handler stubs and minimal repositories |
| Treasury | On-chain allocation and multisig | Not referenced by the running Go path |

HR, a DAO, and a treasury have nothing trustworthy to govern until generation survives a restart. `TODO.md` records these as completed phases. Treat `TODO.md` and the phase plans as a proposal, not as a map of the binary.

### 8. The treasury is the wrong integration, and it is not safe to deploy

`contracts/src/TreasuryCore.sol` sketches allocation buckets (operations, reserves, upgrades, profits) with a pause and a reentrancy guard. Do not deploy it.

- **Buckets are counters, not vaults.** `receiveRevenue` increments `tokenCategoryTotals` and does not segregate tokens. `spendOperational` trusts that counter, then transfers from the whole contract balance.
- **Revenue is not a payment sink.** `receiveRevenue` is `onlyRole(TREASURER_ROLE)`. A client cannot pay the contract. The treasurer pushes funds in.
- **The timelock threshold does not mean what the comment says.** `10000 * 10**18` is 10,000 units of an 18-decimal token, not $10,000. USDC has 6 decimals. There is no price oracle.
- **The security stack is homegrown.** `AccessControl`, `ReentrancyGuard`, `Pausable`, and `MultiSigWallet` reimplement OpenZeppelin. `SafeMath` lives in `ITreasury.sol` on Solidity 0.8, where overflow checks already exist. `TreasuryCore` inherits the multisig and access control together, so the admin role and the signer set are two authority systems on one storage layout. `TreasuryUpgradeable` is not wired as a proxy.
- **Tests cover `TreasuryCore` only.** The governor, token, timelock, and asset manager are unaudited surface area.

The Go module depends on `go-ethereum` and does not call these contracts from the content or payment path. Leave the chain out until an off-chain invoice has been reconciled.

### 9. Security defaults assume a demo

- JWT and service-token fallbacks are `default-jwt-secret` and `default-service-secret` (`src/pkg/service/bootstrap.go`).
- The service token is compared with `==`.
- Gateway CORS allows `*` and the gateway has no auth middleware.
- Compose publishes Postgres, Redis, and Consul on host ports with default credentials.
- Fraud checks in `src/services/payment/fraud_detection.go` match the substrings `proxy`, `vpn`, and `tor`. That is not a control.

These are acceptable only inside a local demo, and nothing in the deploy path forces that.

### 10. Almost nothing is verified

Five Go test files, all under content creation and `pkg/events`. No `.github/workflows`. Contract tests exist for `TreasuryCore` only. Health checks curl `/health` on services that will not stay up without a migrated schema.

A design this wide cannot be refactored safely until the content job has a test that does not call OpenAI: enqueue, run stages against a fake LLM, fail quality, retry, and reach `Review`.

## What is worth keeping

- The content aggregate: type, status, version, word count, statistics. Status names match the pipeline stages.
- Repository interfaces per aggregate, and constructor injection into `ContentPipeline`.
- The stage enum and the retry loop, once they run on a worker and the `defer cancel` bug is fixed.
- Redis Streams with consumer groups, after there is one event type and an outbox.
- The decision to stay on Compose. Do not adopt Kubernetes to fix this.
- `pkg/service/bootstrap.go`: recovery, request id, metrics, health, shutdown. Use it from the one process you keep.

## Recommendations

### Target shape

One deployable until the content loop is durable. Split only at a real seam.

```text
client
  --> API
        POST /api/v1/projects/{projectId}/content  -> 202 + job id
        GET  /api/v1/content/{contentId}           -> status
  --> content_jobs row in Postgres

worker
  --> claims a job
  --> runs the existing stage functions
  --> quality gate (word count, plagiarism, readability)
  --> status = Review, or Failed with a reason
  --> outbox row in the same transaction

invoice worker (later)
  --> on Approved, create a Stripe invoice
```

Do not extract eight department services. If a split is needed later, split the API from the content worker. Both can keep using Postgres. They should not share tables except through an explicit API or an outbox.

### Sequence

1. **One process, one schema owner, one API.** Delete the `go run` launcher or make it a real supervisor. Stop mounting the same handler on two paths. Return `202` and a job id from create-content.
2. **Move `executePipeline` to a worker.** Persist stage and attempt on the content row you already have. A client disconnect must not cancel the job.
3. **Make quality a transition.** `Editing` to `Review` only when the checks pass. Store the failure on the row. Fix `defer cancel` in the retry loop. Do not enforce the final word-count minimum on intermediate drafts. Enforce it on the version that leaves drafting.
4. **One event type, written in the same transaction as the status change.** Pick either `domain/events` or `pkg/events` and adapt the other. Delete the handlers that only log. Do not add Temporal in this step.
5. **Call the decision engine in one place**, if at all: accept or revise after QA. Give it an LLM client that does not panic. Do not let it hire, sign, or pay.
6. **Invoice on approval, off-chain.** Stripe is enough. Quarantine HR, legal, DAO, self-improvement, and `contracts/` so the core module does not import them. A build tag or a separate module is enough. Deleting the files is optional.
7. **Make the remaining path boot.** Match the Dockerfile Go version to `go.mod`. Replace `\i` and the no-op migrator with `goose` or `golang-migrate`. One Compose file, with secrets required outside dev. Add a workflow that runs `go test ./...` and the content job test.

### Explicitly later

- Service discovery. A single process does not need Consul.
- On-chain treasury. If a chain is still wanted after invoices reconcile, use a minimal escrow built on OpenZeppelin, not the current inheritance stack. Commission an audit before any value is held.
- Temporal, or any other workflow engine, only for a process that waits on a human, a timer, and a compensation.
- A real web client. `web/` is a static dashboard and a Node build script. Build it against the job API once that API is stable.

## Suggested first patch

The smallest change that makes the architecture true:

- `POST /api/v1/projects/{projectId}/content` inserts a `Planning` row and returns `202`.
- A goroutine or a `content_jobs` poller in the same binary runs the current pipeline.
- Gateway `WriteTimeout` no longer bounds generation.
- Quality failure sets a terminal status instead of continuing.
- `go test` covers that with a fake `LLMClient`.

Everything else in this review can wait until that patch is in.
