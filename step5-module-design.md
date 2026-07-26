## Step 5: Module Design

**Status:** Design Complete

Recommended shape: keep the existing single Android `:app` Gradle module and generate one cohesive Kotlin/code/document file per PDD module below. These are logical modules under `org.goldenpass.androiduse.memory`, not new Gradle subprojects. Use Ktor 2.3.12 with its existing OkHttp engine, Kotlin serialization, Preferences DataStore, constructor injection, an off-by-default toggle, and a no-op composition until both backend URL and authenticated application session exist. Extend `MemoryResult` with `Pending(writeId)` to represent R14 without weakening the four PRD variants.

### Module List
| Priority | Module (filename) | Filepath | Dependencies | Interface Type | Acceptance Criteria |
|----------|-------------------|----------|--------------|----------------|---------------------|
| 1 | `memory_models_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/domain/MemoryModels.kt` | `[]` | module/types | Defines immutable `MemoryScope`, `MemoryCandidate`, `RetrievedMemory`, `MemoryContext`, typed allowlisted `MemoryMetadata`, and exhaustive `MemoryResult` including the original variants plus `Pending`; constructors/parsers reject blank IDs and invalid/non-finite scores; pure JVM boundary tests pass and no Android/Ktor/provider type is imported. |
| 2 | `memory_config_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/config/MemoryConfig.kt` | `[]` | config | Defines stable agent ID `android_assistant`, default max 5, score `>=0.70`, 2,000 UTF-8 bytes, 2s connect/3s request timeout, one retry, base URL, and default-disabled flag; validates URL/limits and treats missing URL as unconfigured; contains no Mem0 credential or secret property. |
| 3 | `memory_status_reporter_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/observability/MemoryStatusReporter.kt` | `[]` | module/port | Accepts only allowlisted scalar operation/status/timing/count fields and provides no-op/test implementations; API cannot accept memory/candidate/body/header/screen objects; tests prove raw text, credentials, and backend bodies never appear in emitted events. |
| 4 | `memory_gateway_contract_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/domain/MemoryGateway.kt` | `[memory_models]` | module/interface | Declares suspending search/add/list/delete/deleteAll and write-status operations, including pagination and `Pending`; every operation consumes validated scope and returns `MemoryResult`; fake implementation can be substituted without Android/network. |
| 5 | `memory_coordinator_contract_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/domain/MemoryCoordinator.kt` | `[memory_models]` | module/interface | Declares `beginRun`, `completeRun`, and `endRun` with PRD-compatible signatures plus observable pending status; documents retrieve-once, success-only completion, and terminal cleanup semantics; contract is provider-neutral and independently fakeable. |
| 6 | `authenticated_identity_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/identity/AuthenticatedIdentityProvider.kt` | `[memory_models]` | auth/module | Exposes current pseudonymous identity only from an injected application auth provider, never a caller/device ID; absent, blank, expired, or revoked application session yields no identity; interface supports mock identity and account/session invalidation while issuance, refresh, and revocation remain owned by the application auth implementation. |
| 7 | `backend_session_auth_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/identity/ApplicationBackendSession.kt` | `[]` | auth/module | Injectably supplies a short-lived application-backend authorization value per request and exposes missing/expired/invalid state; never owns a Mem0 key, logs tokens, or serializes them into DTOs; tests cover absent/expired/invalid session and refresh delegation, with OAuth callbacks, CSRF, and scope issuance explicitly out of this repository's current auth scope. |
| 8 | `memory_scope_factory_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/identity/MemoryScopeFactory.kt` | `[memory_models, authenticated_identity, memory_config]` | auth/module | Creates a fresh UUID run/operation ID using authenticated identity and stable agent ID; rejects caller user overrides and blank/non-UUID values before I/O; tests cover account switch, absent identity, forged ID, and fresh-per-task IDs. |
| 9 | `memory_candidate_policy_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/policy/MemoryCandidatePolicy.kt` | `[memory_models, memory_config]` | module | Builds/parses candidates only from original request, explicit structured intent, and concise confirmed outcome; retains exactly `schema_version`, `source`, `task_outcome_type`, `locale`, `app_package`, fixes source to `android_assistant`, and rejects unknown/oversize/ungrounded fields; negative tests prove no screenshot/UI tree/history/clipboard/notification/coordinate/raw thought can enter its API or output. |
| 10 | `memory_retrieval_policy_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/policy/MemoryRetrievalPolicy.kt` | `[memory_models, memory_config]` | module | Parses, validates, sorts, deduplicates, scope-checks, score-filters, count-limits, and UTF-8 byte-bounds results; tests cover zero/one/threshold-equal/over-limit/duplicate/stale-when-expiry-is-present/malformed/conflicting/cross-user inputs; produces immutable `MemoryContext` without resolving conflicting facts client-side. |
| 11 | `memory_context_renderer_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/policy/MemoryContextRenderer.kt` | `[memory_models]` | module/formatter | Produces one canonical delimited untrusted-facts block with explicit instruction/safety/permission/current-task precedence; escapes delimiters and formats empty context consistently; golden tests prove identical provider input and that output is not a user-authored message. |
| 12 | `memory_backend_dtos_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/data/MemoryBackendDtos.kt` | `[memory_models]` | module/data parser | Defines Kotlin-serialization request/response DTOs, pagination, pending/confirmed write, opaque scope marker, and redacted error shapes; parses missing/unknown/malformed fields safely and maps only allowlisted metadata; DTO requests carry agent/run correlation but never authoritative `userId`, Mem0 keys, device context, or raw backend bodies. |
| 13 | `memory_settings_store_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/data/MemorySettingsStore.kt` | `[memory_config]` | module/data store | Persists only device-scoped `memory_enabled` in Preferences DataStore, defaults false, and exposes `Flow<Boolean>` plus suspend setter; disabling makes no deletion claim and stores no identity/token/text/response; corruption/I/O tests return safe disabled state. |
| 14 | `memory_search_route_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/data/route/SearchMemoriesRoute.kt` | `[memory_gateway_contract, memory_config, backend_session_auth, memory_backend_dtos, memory_status_reporter]` | api/client route | Calls authenticated `POST /v1/assistant-memory/search`, parses/maps results, enforces configured timeout and at most one safe transient retry; handles offline/401/429/5xx/timeout/malformed response as redacted `Unavailable`; never sends caller-authoritative user ID or calls `api.mem0.ai`. |
| 15 | `memory_collection_route_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/data/route/MemoryCollectionRoute.kt` | `[memory_gateway_contract, memory_config, backend_session_auth, memory_backend_dtos, memory_status_reporter]` | api/client route | Implements authenticated `POST`, `GET`, and `DELETE /v1/assistant-memory` for add, paginated list, and user-scoped delete-all because they share one distinct URL path; add sends an opaque idempotency key and maps 202 to `Pending`, list/delete errors remain redacted, and delete-all requires a caller-provided confirmed action token; missing/expired auth, timeout, malformed data, and transient failures have deterministic MockEngine tests. |
| 16 | `memory_item_route_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/data/route/MemoryItemRoute.kt` | `[memory_gateway_contract, memory_config, backend_session_auth, memory_backend_dtos, memory_status_reporter]` | api/client route | Calls authenticated `DELETE /v1/assistant-memory/{memoryId}` with safe path encoding and session-derived ownership; rejects blank/malformed IDs before I/O and maps 401/403/404/409/429/5xx without leaking bodies; cross-user fixtures cannot delete or disclose a foreign item. |
| 17 | `memory_write_status_route_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/data/route/MemoryWriteStatusRoute.kt` | `[memory_gateway_contract, memory_config, backend_session_auth, memory_backend_dtos, memory_status_reporter]` | api/client route | Calls authenticated `GET /v1/assistant-memory/writes/{writeId}` and maps pending/confirmed/failed without storing candidate text; bounded polling is cancellation-safe and never blocks/restarts the agent loop; blank IDs, auth failure, timeout, malformed status, and redaction tests pass. |
| 18 | `backend_memory_gateway_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/data/BackendMemoryGateway.kt` | `[memory_gateway_contract, memory_scope_factory, memory_search_route, memory_collection_route, memory_item_route, memory_write_status_route]` | module/adapter | Implements `MemoryGateway` by validating scope before dispatching to the four distinct path clients and defensively rejecting foreign scope markers; uses one injected application-scoped Ktor `HttpClient(OkHttp)` off main thread; route delegation, no-network-on-invalid-scope, and user-isolation tests pass. |
| 19 | `noop_memory_gateway_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/data/NoOpMemoryGateway.kt` | `[memory_gateway_contract]` | module/adapter | Every operation returns `Disabled` without network/auth/log access; selected when URL or identity/session is missing and preserves existing behavior; tests assert zero calls and no state mutation. |
| 20 | `default_memory_coordinator_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/orchestration/DefaultMemoryCoordinator.kt` | `[memory_coordinator_contract, memory_gateway_contract, memory_candidate_policy, memory_retrieval_policy, memory_settings_store, memory_status_reporter]` | module | Uses a concurrency-safe per-run state machine to search at most once, cache bounded context, gate search/add by enablement, and fail open to empty context; completion is success/explicit-request-only, idempotent, maps accepted writes to pending until confirmation, and never rolls back tasks; R1, R4-R6, R10-R15 plus duplicate/race/cancellation tests pass and `endRun` clears all transient state. |
| 21 | `agent_memory_contract_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/IAgent.kt` | `[memory_models]` | module/interface integration | Extends `getNextAction` (or introduces `AgentRequest`) with structured `MemoryContext` while keeping screenshot/UI tree ephemeral; no memory is appended to `ChatMessage` or conversation history; compile-time fake-agent tests preserve empty-context backward behavior. |
| 22 | `provider_memory_adapters_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/MemoryAwarePromptAdapter.kt` | `[agent_memory_contract, memory_context_renderer]` | module/adapter | Supplies a shared renderer/helper consumed by Gemini, OpenAI, and Anthropic so all receive equivalent delimited context at non-user prompt level; empty context adds no synthetic message; adapter golden tests verify parity, injection resistance, model switching, and unchanged action format. |
| 23 | `memory_composition_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/MemoryComposition.kt` | `[memory_config, authenticated_identity, backend_session_auth, memory_settings_store, backend_memory_gateway, noop_memory_gateway, default_memory_coordinator]` | config/composition root | Constructor-wires config, Ktor client, auth hooks, gateway, coordinator, and settings dependencies without a DI framework; selects no-op when URL/auth is absent and never embeds a Mem0 credential; integration tests cover configured/unconfigured/account-change composition and client shutdown ownership. |
| 24 | `accessibility_memory_orchestration_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/UIAgentAccessibilityService.kt` | `[memory_scope_factory, default_memory_coordinator, agent_memory_contract, memory_composition]` | entrypoint integration | Begins once before first model call, reuses one context for every step, writes only at existing successful `done` or structured explicit-request boundary, and centralizes `endRun` for done/cancel/max-step/timeout/null/model/API/parse/unknown/repeat/interruption/destruction; fresh UUID and lifecycle-safe coroutine tests cover every terminal path; existing overlays, screenshots, gestures, voice, model selection, step limits, and loop behavior remain unchanged. |
| 25 | `memory_settings_state_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/ui/MemorySettingsState.kt` | `[memory_models]` | module/UI state | Defines immutable `Disabled`, `Loading`, `Empty`, `Content`, `Unavailable`, and `Error` states plus delete confirmation events; maps results without persisting raw list content; unit tests cover all transitions and pending/error presentation. |
| 26 | `memory_settings_viewmodel_Kotlin.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/ui/MemorySettingsViewModel.kt` | `[memory_settings_state, memory_settings_store, memory_gateway_contract, memory_scope_factory, memory_status_reporter]` | component/state holder | Loads/list/deletes under current authenticated scope, permits management while task memory is disabled, and requires explicit delete-all confirmation; handles pagination, cancellation, unavailable/auth/account-switch states without cross-user carryover; fake-gateway tests cover toggle, list, delete-one, confirmed/cancelled delete-all, pending, and errors. |
| 27 | `memory_settings_screen_Compose.prompt` | `app/src/main/java/org/goldenpass/androiduse/memory/ui/MemorySettingsScreen.kt` | `[memory_settings_state, memory_settings_viewmodel]` | component/page | Renders accessible Material 3 toggle, loading/disabled/empty/content/unavailable/error states, delete-one, and delete-all confirmation; explains disabling does not delete existing remote memories and exposes retry affordance; Compose tests verify semantics, confirmation, callbacks, and all required states. |
| 28 | `settings_memory_wiring_Compose.prompt` | `app/src/main/java/org/goldenpass/androiduse/SettingsActivity.kt` | `[memory_settings_screen, memory_composition]` | entrypoint/page integration | Adds memory controls/management to the existing settings surface without exposing backend/Mem0 credentials; obtains its state holder from the composition root and preserves API-key settings; instrumentation navigation and lifecycle tests pass with no new manifest activity required. |
| 29 | `memory_testkit_Kotlin.prompt` | `app/src/test/java/org/goldenpass/androiduse/memory/testkit/MemoryTestKit.kt` | `[memory_models, memory_gateway_contract, authenticated_identity, backend_session_auth, memory_status_reporter]` | test module | Provides deterministic fake gateway/auth/session/reporter/clock/delay and fixtures for boundary, malformed, conflicting, foreign-user, terminal, and transport cases; records calls without logging forbidden payloads; supports tests with no live backend, Mem0, model, account, or network. |
| 30 | `memory_build_config_Gradle.prompt` | `app/build.gradle.kts` and `gradle/libs.versions.toml` | `[memory_config]` | config/build integration | Adds compatible Ktor content-negotiation/JSON/MockEngine, Kotlin serialization, coroutines-test, DataStore, and Compose UI-test aliases while staying on pinned Kotlin/Ktor/Compose lines; exposes only non-secret backend URL/default enablement and never a Mem0 key; JDK 17 unit/instrumentation/lint/assemble configuration resolves. |
| 31 | `memory_backend_contract_Markdown.prompt` | `docs/memory-backend-contract.md` | `[memory_search_route, memory_collection_route, memory_item_route, memory_write_status_route]` | documentation | Documents all four distinct URL paths/six operations, JSON schemas, session-derived user authorization, pagination, timeout/retry, idempotency, pending confirmation, and redacted error shape; states backend rejects forged user scope and owns Mem0 credentials; examples contain no real secret or sensitive device content. |
| 32 | `memory_privacy_readme_Markdown.prompt` | `README.md` | `[memory_backend_contract, memory_build_config]` | documentation | Documents non-secret setup, off-by-default behavior, server-side-only Mem0 credentials, fail-open behavior, and deletion semantics; explicitly lists screenshots/UI trees/fields/clipboard/notifications/coordinates/history/reasoning as never retained; includes test/build commands and JDK 17 requirement. |

### Dependency Graph
```text
memory_models
├── memory_gateway_contract ───────────────┐
├── memory_coordinator_contract            │
├── authenticated_identity ─┐              │
├── memory_candidate_policy │              │
├── memory_retrieval_policy │              │
├── memory_context_renderer │              │
├── memory_backend_dtos ─────┼─> route modules ─> BackendMemoryGateway ─┐
└── memory_settings_state    │                                      │
memory_config ───────────────┼──────────────────────────────────────┤
backend_session_auth ────────┘                                      │
memory_status_reporter ───────────────> route/coordinator modules    │
memory_settings_store ─────────────────> DefaultMemoryCoordinator <──┘
                                                │
IAgent + MemoryContextRenderer ─> provider adapter helper
                                                │
MemoryScopeFactory + Coordinator + IAgent ─> UIAgentAccessibilityService
                                                │
CompositionRoot ────────────────────────────────┘
MemorySettingsStore + Gateway + ScopeFactory ─> ViewModel ─> Compose Screen ─> SettingsActivity
route modules ─> backend contract docs ─> README
```

The numbered priorities are a valid topological ordering: every dependency appears at a lower priority and there are no cycles. The production dependency direction is ports/domain → policy/data adapters → coordinator/composition → service/UI entry points. Tests depend inward and are not runtime dependencies.

### Interface Sketches

#### `memory_models`
- Type: module/types
- Key types: `MemoryScope`, `MemoryCandidate`, `MemoryMetadata`, `RetrievedMemory`, `MemoryContext`, `MemoryResult.Success/Disabled/Unavailable/Rejected/Pending`
- Data source: transient values only; no Android memory-content persistence.

#### `authenticated_identity` / `backend_session_auth`
- Type: auth ports
- Key functions: `suspend fun currentIdentity(): AuthenticatedIdentity?`, `suspend fun authorizationHeader(): String?`, session invalidation/refresh delegation.
- Contract: application auth owns issuance, validation, refresh, expiry, and revocation. The memory layer consumes it and disables itself when absent/expired. No OAuth callback or CSRF route exists in this Android repository.

#### `MemoryGateway`
- Type: module interface
- Key functions: declared PRD search/add/list/delete/deleteAll plus `getWriteStatus(writeId, scope)`; list uses a page request/result.
- Contract: local scope validation is defense in depth; backend session is authoritative for user ownership.

#### Route modules
- Type: API client routes
- Endpoints: `POST /v1/assistant-memory/search`; `POST|GET|DELETE /v1/assistant-memory`; `DELETE /v1/assistant-memory/{memoryId}`; `GET /v1/assistant-memory/writes/{writeId}`.
- Data source/config: injected `HttpClient`, backend base URL, short timeouts, one retry, and application session header. No Mem0 endpoint/key.

#### `MemoryCoordinator`
- Type: module
- Key functions: `beginRun(task, scope): MemoryContext`, `completeRun(candidate, scope): MemoryResult<String>`, `endRun(runId)`, optional pending-status observation.
- Contract: once-per-run retrieval cache, fail open, policy gate, idempotent completion, transient state cleanup.

#### `IAgent` / provider adapter helper
- Type: provider-neutral module
- Key function: `getNextAction(AgentRequest(history, screenshot, uiTree, memoryContext))`.
- Contract: memory is structured non-user context; the same canonical renderer feeds all provider prompt builders.

#### `MemorySettingsViewModel` / `MemorySettingsScreen`
- Type: state holder/component
- Key functions/events: `setEnabled`, `refresh`, `deleteOne`, `requestDeleteAll`, `confirmDeleteAll`, `dismissDeleteAll`.
- Props/state: immutable required UI-state algebra and event callbacks; authenticated management remains available while task-time use is disabled.

### Integration Points (Entry Point Wiring)
| Module | Entry Point File | Action | Detail |
|--------|------------------|--------|--------|
| build/config modules | `gradle/libs.versions.toml`, `app/build.gradle.kts`, `local.properties.example` | add dependencies/config | Add compatible aliases/plugins and non-secret `memory.backend.base.url`; never add a Mem0 key. |
| `MemoryComposition` | `UIAgentAccessibilityService.kt`, `SettingsActivity.kt` | construct/inject | Create/reuse application-scoped client and constructor-wire no-op or backend implementation. No Hilt/Koin. |
| `MemoryScopeFactory` / coordinator | `UIAgentAccessibilityService.kt` | task lifecycle wiring | Start before first action, pass cached context per step, complete at `done`, clear through one terminal cleanup helper and service lifecycle callbacks. |
| `IAgent` / prompt helper | `IAgent.kt`, `GeminiAgent.kt`, `OpenAIAgent.kt`, `AnthropicAgent.kt` | change contract/import helper | Accept `MemoryContext` structurally and render the shared untrusted block in each provider-specific prompt without adding a `ChatMessage`. |
| memory settings screen | `SettingsActivity.kt` | include composable | Add enablement and management section to existing settings page; no nested route/index/redirect needed in native Android. |
| string/accessibility content | `app/src/main/res/values/strings.xml` | add resources | Add localized labels, state descriptions, privacy explanation, errors, and delete-all confirmation copy. |
| instrumentation tests | `app/src/androidTest/.../memory/ui/MemorySettingsScreenTest.kt` | register test source | Compose semantics tests run via existing instrumentation runner; no production entry point. |
| backend/privacy docs | `README.md`, `docs/memory-backend-contract.md` | documentation link | Link setup/privacy and the external backend contract from README. |

No runtime module is orphaned: policies and route clients are reached through `DefaultMemoryCoordinator`/`BackendMemoryGateway`; those are selected by `MemoryComposition`; task behavior enters through `UIAgentAccessibilityService`; management enters through `SettingsActivity`. `memory-testkit` and documentation are intentionally non-runtime.

### Guard/Cross-Cutting Concern Impacts
| Module | Concern | Required Action |
|--------|---------|-----------------|
| identity, scope factory, all routes | Auth/session guard | Inject application identity/session ports; reject absent/expired/invalid session and caller user overrides before I/O. The backend derives the authoritative principal. There is no existing Android middleware or bypass list to modify. |
| collection/item/write routes | Authorization/isolation | Omit authoritative user ID from requests, require session auth, validate opaque scope binding, and never display/inject/delete foreign results. |
| coordinator/service | Availability/lifecycle | Fail search open, use bounded timeouts/retries, never recursively restart the loop, clear all runs on every terminal path and service destruction. |
| candidate/retrieval policies | Privacy/validation | Make forbidden device/transcript inputs structurally unavailable; allowlist metadata; bound, deduplicate, validate, and label retrieved text as untrusted. |
| renderer/providers | Prompt precedence | Insert canonical delimited context below system/safety controls and never as user chat; remembered app preferences remain advisory and existing installed/enabled/intent fallback remains authoritative. |
| settings store/UI | User control | Default off; disabling stops future task search/add but not management/deletion and never claims remote deletion; confirm delete-all explicitly. |
| observability/routes/coordinator | Redaction | Emit only allowlisted categories/counts/timing; never log tokens, headers, memory/candidate text, screen data, prompt/reasoning, or raw bodies. |
| service/providers | Regression boundary | Preserve overlay, screenshot filtering, ghosting, click/type/swipe/gesture, voice, model selection, max-step, repeated-action, and action parsing behavior. |
| build/tests | Verification | Add deterministic R1-R20 traceability, a negative test for every MUST NOT, provider parity, MockEngine transport tests, all terminal-path tests, UI states, existing regressions, lint, instrumentation, and assemble. |

### Route Cross-Check
| Required logical operation | Distinct URL path | Owning module |
|----------------------------|-------------------|---------------|
| Search | `POST /v1/assistant-memory/search` | `memory_search_route` |
| Add | `POST /v1/assistant-memory` | `memory_collection_route` |
| List | `GET /v1/assistant-memory` | `memory_collection_route` |
| Delete all | `DELETE /v1/assistant-memory` | `memory_collection_route` |
| Delete one | `DELETE /v1/assistant-memory/{memoryId}` | `memory_item_route` |
| Confirm pending write | `GET /v1/assistant-memory/writes/{writeId}` | `memory_write_status_route` |

All PRD gateway operations and the recommended R14 confirmation operation are covered. The external backend implementation, PostgreSQL schema/migrations, Mem0 adapter, and auth issuance/callback endpoints are explicitly outside this Android repository and therefore are contractual dependencies documented here, not Android code modules.

---
*Proceeding to Step 6: Research Dependencies*
