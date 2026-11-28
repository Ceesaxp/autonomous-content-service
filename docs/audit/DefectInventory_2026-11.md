# Defect inventory — November 2026

Companion to the [architecture and design review](ArchitectureReview.md). The review sets priorities and a delivery sequence; this file lists the individual defects behind it, so each can become an issue or a test.

**Baseline:** [`25032e7`](https://github.com/Ceesaxp/autonomous-content-service/commit/25032e70e1ea56eaaa94463e866698cc5117786a) on `master`. Line numbers refer to that revision.

## How to read this

**Reach** says whether the defect can happen today:

- **Reachable**: on a path served by a shipped binary (`src/cmd/*`), or on a build or deploy path in `docker/` or `contracts/scripts/`.
- **Latent**: in code that no shipped binary constructs or routes to. Each latent item names what would have to be wired for it to become reachable.
- **Blocks**: stops a fresh install or the test suite before any request is served.

**Severity**:
- **Critical**: loses money or data, or lets an unauthenticated caller cause a consequential state change.
- **High**: wrong results or a security weakness on an important path.
- **Medium**: correctness or robustness problem with a narrower impact.
- **Low**: hygiene.

**Method:** Go findings come from reading the source plus the runs listed under [Environment](#environment). Docker and Compose findings come from static inspection only; no container was started. Solidity findings come from reading the source; the compile and test numbers are taken from the architecture review's Hardhat run.

## Summary

| Area | Blocks | Critical | High | Medium |
|---|---|---|---|---|
| Install, deploy, tests | 5 | – | 1 | 2 |
| Auth and API | – | 1 | 3 | 3 |
| Money (Go) | – | 2 | 4 | 2 |
| Treasury contracts | 1 | 2 | 3 | 3 |
| Content and decisions | – | – | 6 | 3 |
| Governance, legal, HR | – | – | 3 | 1 |

---

## 1. Install, deploy, and tests

| ID | Defect | Location | Reach | Sev |
|---|---|---|---|---|
| D1 | The simple and standard image builds the `go run` launcher. The Alpine runtime lacks the Go toolchain and service source needed to start it. | `docker/services/api/Dockerfile:20-35`, `src/main.go:43-52` | Blocks (`docker-compose.yml`, `simple`) | – |
| D2 | Microservices Compose sets `DATABASE_URL`, `REDIS_URL` and `CONSUL_URL`, which no Go code reads. It never sets the `JWT_SECRET` and `LLM_API_KEY` that `config.LoadConfig` requires, so each service exits at startup. | `docker/docker-compose.microservices.yml`, `src/config/config.go:76-100` | Blocks (microservices stack) | – |
| D3 | The nine microservice builders use `golang:1.21-alpine`; `go.mod` requires `go 1.23.8` (toolchain `go1.24.0`). | `docker/services/*/Dockerfile:2`, `go.mod:3-5` | Blocks (microservices images, unless automatic toolchain download succeeds) | – |
| D4 | Schema installation fails or is incomplete.<br>• `RunMigrations` is a no-op.<br>• `schema.sql` uses `\i` includes that don't resolve under `docker-entrypoint-initdb.d`.<br>• `legal_schema.sql` has 65 MySQL-style `INDEX` lines inside `CREATE TABLE`, which PostgreSQL rejects, even when the include resolves.<br>• `compliance_checks` is defined twice, with different columns. | `database.go:25-35`, `schema.sql:7,10,564-570`, `legal_schema.sql:84-89 …`, `hr_schema.sql:526` | Blocks | – |
| D5 | The repository SQL doesn't match the DDL.<br>• `clients.billing_address` vs `billing_street`/`billing_city`/…, so `ClientRepository.FindByID` always fails and `CreateProject` returns "Client not found".<br>• `projects.requirements` and `projects.metadata` don't exist.<br>• Table names don't match: `talents` vs `talent`, `governance_configs` vs `governance_config`.<br>• Never created: `policies`, `ethical_guidelines`, `decision_templates`.<br>• Transaction columns `payment_reference` and `processed_at` vs `external_reference` and `timestamp`. | `repositories.go:36,63,73,221,311,333,776`, `schema.sql:135-139,165,229`, `hr_repositories_minimal.go:28`, `governance_repository.go:759`, `decision_repository.go:233,335,398` | Reachable (every gateway project or content request) | High |
| D6 | Both Go packages that have tests fail.<br>• `content_creation`: the tests mock `EventRepository.Create`, but `recordEvent` calls `Save` from a detached goroutine, and the mock's panic kills the test binary. Behind that, the mock LLM output fails `Content.Validate()` word counts.<br>• `pkg/events`: `WorkflowEngine.StartWorkflow` runs steps synchronously with real waits, so the package takes about 240s and `TestWorkflowConcurrency` sees 0 active workflows. Retries via `time.AfterFunc` never report failure. A `Skipped` step is overwritten with `Completed`. | `pipeline.go:351-355`, `pipeline_test.go:345,444,553,587`, `workflows.go:103-111,156,167,256`, `workflows_test.go:415` | Blocks (CI) | – |
| D7 | Data races, confirmed with `-race`.<br>• `WorkflowManager.workflows` and `engine.activeWorkflows` are unguarded maps. The shipped HTTP content handler invokes the pipeline directly, and `StartContentWorkflow` has no production caller.<br>• `InMemoryContextManager.GetContext` returns a shared window pointer, and `SerializeContext` marshals after `RUnlock`. The shipped pipeline uses locked `SwitchContext` and `AddEntry` operations. The reported read races require a caller that reads the shared window or serializes it concurrently with writes. | `workflows.go:108,184,529,542,555,567`, `event_integration.go:287-300`, `content_handlers.go:109-119`, `context_manager.go:79-100,154-156,194-204` | Latent for the workflow-map and context read paths | Medium |
| D8 | Docker hygiene.<br>• There is no `.dockerignore`, and the Hardhat image does `COPY . ./` of `contracts/`, which would bake in a local `contracts/.env` holding `PRIVATE_KEY`.<br>• Postgres, Redis, Consul (`agent -dev`, no ACL) and Grafana (`admin/admin`) are published with default credentials.<br>• The Hardhat image runs as root. | `docker/services/hardhat/Dockerfile`, `docker/docker-compose*.yml` | Reachable (build and deploy) | Medium |

## 2. Authentication and API

Only `content-service` mounts authentication. It does so through `ServiceBootstrap.RegisterRoutes`, which attaches `ServiceToServiceMiddleware` to `/api` (`src/pkg/service/bootstrap.go:117-123`). No other binary in `src/cmd/` mounts any auth middleware.

| ID | Defect | Location | Reach | Sev |
|---|---|---|---|---|
| A1 | No authentication on the gateway or on seven of the eight other services. CORS is `*`. This exposes `/payments/process`, `/payments/refund`, `/treasury/allocate`, `/system/emergency` and the project and content routes on host ports. Handlers trust caller-supplied IDs with no tenant ownership check. | `src/cmd/{api-gateway,financial-service,decision-service,…}/main.go`, `api/routes.go:26-37`, `api-gateway/main.go:199` | Reachable | Critical |
| A2 | Content-service auth uses insecure defaults.<br>• `SERVICE_SECRET` falls back to `default-service-secret` and `JWT_SECRET` to `default-jwt-secret`, and neither is in `.env.microservices.example`.<br>• `X-Service-Token: default-service-secret` bypasses JWT entirely.<br>• The comparison is `==`, not constant-time.<br>• Tokens without `exp` never expire. | `bootstrap.go:72-73`, `auth/middleware.go:110,149`, `docker-compose.yml:79` (`changeme`) | Reachable (content-service) | High |
| A3 | The decision override takes its audit actor from the request body. | `api/handlers/decision_handlers.go:132` | Reachable (decision-service) | High |
| A4 | Route defects.<br>• Content-service mounts `{project_id}`, but the shared handler reads `vars["projectId"]`, so the authenticated route always fails UUID parsing.<br>• `/governance/proposals/active` and `/decisions/metrics` are shadowed by `/{id}` routes. | `content-service/main.go:177`, `content_handlers.go:89`, `governance_handlers.go:41,89`, `decision-service/main.go:110,118` | Reachable | High |
| A5 | About 89 handlers return `err.Error()` to the client, leaking driver messages. There is no consistent JSON error format and no `MaxBytesReader`. | `src/api/handlers/*` | Reachable | Medium |
| A6 | `ORDER BY %s` built from the user-supplied `sort_by`, an SQL injection. | `governance_repository.go:115,478` | Latent: the shipped governance service uses `SimpleGovernanceServiceImpl`, whose list methods return "not implemented" before reaching the repository (`simple_implementations.go:58-60`). Reachable once the full governance service is wired. | Medium (High when wired) |
| A7 | Stored XSS: message content, content titles and LLM or user text go into `innerHTML` unescaped. The web client also decides who you are from `?clientId=` or `localStorage`. | `web/assets/js/dashboard/messages.js:288`, `content.js:109`, `onboarding.js:328,339`, `core.js:15` | Latent: the gateway passes `nil` dashboard and onboarding handlers (`api-gateway/main.go:140-147`), so those API calls 404. Reachable once mounted. | Medium (High when wired) |

## 3. Money (Go)

| ID | Defect | Location | Reach | Sev |
|---|---|---|---|---|
| M1 | Payments are marked `Completed` without a processor; the card, bank and crypto functions `return nil`. Failed inserts are swallowed and the response still says completed. | `financial_handlers.go:85-97,490-506` | Reachable (financial-service, unauthenticated) | Critical |
| M2 | Refunds don't look up the original transaction or check the amount, leave ClientID as `uuid.Nil`, and always report "processed". `GetPaymentStatus` invents `"completed", 100.00 USD` on a lookup error. The treasury balance and history are hard-coded, and `/treasury/allocate` echoes "completed". | `financial_handlers.go:109-175,380-467` | Reachable | Critical |
| M3 | The handler stores `amount*100` (`float64` cents) in a `DECIMAL(10,2)` column that the rest of the code treats as dollars. Money is `float64` throughout pricing (with a FIXME saying not to). `int64(x*100)` truncates, so 0.29 becomes 28 cents. | `financial_handlers.go:58`, `project.go:32-33`, `pricing.go`, `financial/event_integration.go:148-160` | Reachable (M3 handler) / Latent (pricing) | High |
| M4 | `CryptoProcessor.ProcessRefund` signs and broadcasts ETH to `0x000…000`, which burns treasury funds. | `payment/processors/crypto_processor.go:325-337` | Latent: no binary constructs `NewCryptoProcessor` | High (Critical when wired) |
| M5 | Stripe.<br>• `ProcessWebhook` passes `""` as the signature, so every webhook is rejected.<br>• There is no webhook route and no event-ID dedupe.<br>• No `IdempotencyKey` on PaymentIntent or refund creation, and retries call `ProcessPayment` again, so a timeout followed by a retry double-charges.<br>• Refunds pass the internal UUID as the PaymentIntent ID. | `stripe_processor.go:114,223,268,315`, `payment/service.go:253-296` | Latent: no binary constructs `NewStripeProcessor` | High (Critical when wired) |
| M6 | Refund limits are checked and then written with no lock or transaction, so concurrent refunds can exceed the payment. `RefundedAmount += NetRefund` under-counts. | `payment/service.go:463-552` | Latent | High |
| M7 | Crypto payment detection accepts any transaction to the wallet: it doesn't check sender, amount or payment ID, and the ERC-20 path doesn't check the recipient. A nil `tx.To()` (contract creation) panics, and `.Int64()` on wei overflows above about 9.2 ETH. | `crypto_processor.go:257,260,556-586` | Latent | Medium |
| M8 | Fraud detection and invoices.<br>• Velocity is hard-coded to 3, so every payment is flagged if the limit is 3 or less.<br>• Proxy detection is a substring match on `proxy`/`vpn`/`tor`.<br>• The blacklist map is written without a lock.<br>• Final invoices use a hard-coded `totalPaid = 1500.0`. | `fraud_detection.go:175,300,509`, `financial/event_integration.go:139` | Latent | Medium |

## 4. Treasury contracts

Hardhat results come from the architecture review: 54 files compiled; the treasury suite had 18 passing and 6 failing tests; local deployment failed on the missing `initialize`. The only test file covers `TreasuryCore`.

| ID | Defect | Location | Reach | Sev |
|---|---|---|---|---|
| T1 | `deploy.js` encodes `initialize()`, but `TreasuryCore` initializes in its constructor and has no such function. Storage behind `TreasuryUpgradeable` would be empty. | `scripts/deploy.js:38`, `TreasuryCore.sol:96`, `TreasuryUpgradeable.sol:58-66` | Blocks (deployment) | – |
| T2 | The multisig doesn't guard the money paths. Money and config functions use single-address roles, and the deployer holds `DEFAULT_ADMIN_ROLE`, so one compromised deployer key can grant itself `TREASURER_ROLE` and call `transferFunds`. | `TreasuryCore.sol:100-101,226-232` | Reachable (if deployed) | Critical |
| T3 | Emergency withdrawal concentrates authority in one role.<br>• `TreasuryCore`: `EMERGENCY_ROLE` can both `pause()` and, while paused, `emergencyWithdraw` any amount of any token to **any recipient address**. Only `DEFAULT_ADMIN_ROLE` can unpause.<br>• `TreasuryGovernanceIntegration`: `emergencyWithdraw` has no pause requirement or limit, but always pays the **configured `emergencyRecipient`**, and that recipient is itself granted `EMERGENCY_ROLE`. `GOVERNANCE_ROLE` can change the recipient. | `TreasuryCore.sol:263-271,427-433`; `TreasuryGovernanceIntegration.sol:141,151,274-284,314-321` | Reachable (if deployed) | Critical |
| T4 | Multisig tiers are inverted: amounts below the first tier need `required` (3), while the 1000e18 tier needs 2. Tiers are in wei, so ERC-20 transfers (value 0) skip them. `updateApprovalThreshold` accepts 0. | `security/MultiSigWallet.sol:125-132,215-224,385` | Reachable (if deployed) | High |
| T5 | ERC-20 `transfer` and `transferFrom` results are ignored (no SafeERC20). ETH goes out via `.transfer`, which fails for smart-wallet recipients. | `TreasuryCore.sol:125,333-337` | Reachable (if deployed) | High |
| T6 | Governor customizations are dead.<br>• The quorum override reads its timepoint argument as a proposal ID.<br>• Proposers choose their own proposal type, so a treasury spend can be labelled "Emergency" for a 1-day vote.<br>• `requiresTimelock` and `emergencyBypass` are never read. | `governance/DAOGovernor.sol:280-289,350` | Reachable (if deployed) | High |
| T7 | The timelock is broken.<br>• `_setMinDelay` is empty, so `updateDelay` changes nothing.<br>• `scheduleEmergency` uses 2h, below the 24h minimum, so it always reverts.<br>• The guardian lacks `CANCELLER_ROLE`. | `governance/GovernanceTimelock.sol:207,259,376-379` | Reachable (if deployed) | Medium |
| T8 | Accounting is wrong.<br>• The timelock threshold is a raw `10000e18` regardless of token decimals, and splitting a transfer avoids it.<br>• `getFinancialSummary` reads `categoryTotals[REVENUE]`, which `_distributeRevenue` never writes.<br>• `receiveRevenue` is treasurer-only and its buckets are counters over one shared balance.<br>• Rebalancing adds up balances with different decimals, and `_rebalanceAsset` is empty. | `TreasuryCore.sol:81,115-151,162-170,187-191,349-402`, `AssetManager.sol:87-101,252-262` | Reachable (if deployed) | Medium |
| T9 | Tooling.<br>• Goerli and Mumbai targets are both shut down.<br>• `hardhat-waffle` and ethers v5 are deprecated.<br>• OpenZeppelin 4.x, with homegrown AccessControl, ReentrancyGuard and SafeMath on Solidity 0.8.<br>• The USDC address in the deploy script is not real USDC. | `hardhat.config.js`, `package.json`, `scripts/deploy.js:99` | Reachable (deploy path) | Medium |

## 5. Content pipeline and decisions

| ID | Defect | Location | Reach | Sev |
|---|---|---|---|---|
| C1 | `OpenAIClient.GenerateText`, `GenerateOptions` and `AnalyzeRisksBenefits` `panic("unimplemented")`. Decision-service constructs this client, and the decision engine calls these methods during option generation, so ordinary decision processing crashes the request. | `content_creation/interfaces.go:78-91`, `decision-service/main.go:48-62`, `decision_engine.go:603-619` | Reachable (decision-service) | High (release blocker) |
| C2 | Every decision scoring factor is a constant (0.8, 0.7, 0.3, 0.9, 0.75), so every option scores 0.765, confidence works out to 0.38, and auto-approve never passes. `execute*Decision` reports fake success ("payment processed"). | `decision_engine.go:621-640,714,804-843,856-879` | Reachable (decision-service) | High |
| C3 | Content generation runs synchronously in the request: 9+ LLM calls, 3 retries each, 60s stages, against a 15s gateway `WriteTimeout` and a 30s client timeout. | `content_handlers.go:109-117`, `api-gateway/main.go:153-155`, `interfaces.go:101` | Reachable (gateway) | High |
| C4 | Templates and research.<br>• Newsletter, website copy, product description and press release have no templates, and social posts have no outline/finalize templates, so those types fail every retry.<br>• Research output is never referenced by the outline template. | `prompt_templates.go`, `pipeline_stages.go:92` | Reachable (gateway) | High |
| C5 | Quality doesn't gate anything.<br>• The production `SimplePlagiarismAPI` always returns 0.95, and `PLAGIARISM_API_*` is read but unused.<br>• Failed checks are printed and content still reaches Review.<br>• The engagement score is the model grading its own text.<br>• The full QA and multi-pass reviewer are wired only in tests. | `interfaces.go:775`, `pipeline.go:208-249`, `quality_checker.go`, `multi_pass_reviewer.go:541` | Reachable (gateway) | High |
| C6 | Prompt injection: the client `Title` is checked only for being non-empty and goes raw into every template and search query. Fetched pages go raw into prompts via an unbounded `io.ReadAll`. | `content_handlers.go:104`, `researcher.go:271,354`, `interfaces.go:322` | Reachable (gateway) | High |
| C7 | Pipeline mechanics.<br>• `defer cancel()` inside the retry loop.<br>• `MaxRetries <= 0` returns `(nil, nil)`, which is then dereferenced.<br>• The backoff is linear and ignores ctx.<br>• `UpdateContent` enforces final word counts on intermediate drafts.<br>• `recordEvent` drops its ctx and spawns an untracked goroutine per event. | `pipeline.go:149,272-276,317,351`, `content.go:94-102,126-138` | Reachable (gateway) | Medium |
| C8 | The search API key goes in the query string, and `url.Error` messages that include it are printed to stdout. | `interfaces.go:255`, `researcher.go:260` | Reachable (when search is configured) | Medium |
| C9 | Self-improvement makes no model calls: prompt testing is substring heuristics plus random noise, and "LLM benchmarking" reads a static table with invalid model IDs. `main` passes `nil` prompt and experiment repositories, so `POST /optimize/prompts` hits a nil interface. Risk-service passes a `nil` payment repository. | `optimization_engine.go:38,172-188,663-691`, `self-improvement-service/main.go:52-62`, `risk-service/main.go:44`, `financial_risk_analyzer.go:268` | Reachable (those services) | Medium |

## 6. Governance, legal, HR

| ID | Defect | Location | Reach | Sev |
|---|---|---|---|---|
| G1 | Contract signing proves nothing.<br>• The integrity check is `hashMatches := true`.<br>• Any two signatures, even from the same signer, mark a contract `Signed`.<br>• Signatures are inserted with `contract_id = uuid.Nil`, which violates the FK.<br>• `VerifySignature` reads back an `is_valid` flag that was set to true on insert.<br>• `SubmitReport` marks reports Filed with a made-up `CONF-<unix>` ID. | `legal_compliance/service.go:1081-1086,1387,1807-1810`, `legal_repositories_minimal.go:468,529` | Reachable (legal-service with mock providers, unauthenticated) | High |
| G2 | HR writes pass `map[string]interface{}` fields straight to `ExecContext`. `lib/pq` can't encode them, so `POST /api/v1/talent` and similar calls always fail. HR `HourlyRate` is tagged `db:"-"`. | `hr_repositories_minimal.go:37,556` | Reachable (hr-service) | High |
| G3 | The shipped governance service is `SimpleGovernanceServiceImpl`, where 44 methods (including `CastVote` and execution) return "not implemented". The full implementation takes `VoterID` from the request body and never verifies the signature (a unique constraint does stop double votes). | `governance-service/main.go:41`, `simple_implementations.go:74-76`, `dao_governance/service.go:288-331` | Reachable (stubs) / Latent (voter spoofing) | High |
| G4 | 109 repository methods return `nil` or empty and report success, including `EventRepository.Save` (so no domain event is stored), the whole ContentVersion repository and `Project.FindByClientID`. "Not found" comes back as `nil, nil`, and callers then dereference it. No `BeginTx` anywhere. | `repositories.go:485-515,674-680`, `legal_repositories_minimal.go:250`, `legal_compliance/service.go:1329` | Reachable | Medium |

## Not defects, but worth tracking

- **Lint:** 36 `golangci-lint` issues: 18 errcheck, 4 ineffassign, 14 staticcheck quick-fixes.
- **Out-of-date docs:**
  - `TODO.md` marks Phases 1–5 and 100 complete; see the status note there.
  - The README refers to a `/tests` directory that doesn't exist.
  - CLAUDE.md's `go build -o content-service ./src` builds only the launcher.
- **Go conventions:** logging is `log.Printf`/`fmt.Println`, not `log/slog`. Routing is `gorilla/mux`, where the standard `net/http` mux patterns would do.

## Environment

| Item | Value |
|---|---|
| Revision | `25032e7` |
| Go | 1.24.7 linux/amd64, with the module toolchain line set to `go1.24.0` |
| golangci-lint | 2.5.0 (built with go1.25.1), default linters, `./...` |
| Commands run | `go build ./...` (pass), `go vet ./...` (pass), `golangci-lint run ./...` (36 issues), `go test ./...`, focused `go test -race` on `content_creation` and `pkg/events` |
| Race counts | 29 race reports in `InMemoryContextManager` (`content_creation`); races on both workflow maps in `pkg/events` |
| Docker | Not run; Dockerfile and Compose findings are from static inspection |
| Solidity | Not compiled here (the solc download was blocked); Hardhat numbers above are from the architecture review |
