## Step 3: Tech Stack Research

**Status:** Research Complete

The repository scan resolves the earlier ambiguity sufficiently to recommend an implementation path. This is a single Android `:app` module using Kotlin, Compose Material 3, a version catalog, Ktor client core with the OkHttp engine, provider-specific Gemini/OpenAI/Anthropic clients, JUnit 4, AndroidX instrumentation, and an `AccessibilityService`-owned `SupervisorJob + Dispatchers.Main` scope. Keep those choices and introduce logical package boundaries inside `org.goldenpass.androiduse`; do not create new Gradle modules or add a DI framework.

### Documentation References

| Technology | Official Docs | Key Pages |
|-----------|---------------|-----------|
| Android / AccessibilityService | https://developer.android.com/reference/android/accessibilityservice/AccessibilityService | System-managed service lifecycle, `onServiceConnected`, `onInterrupt`, and `onDestroy` |
| Android app architecture | https://developer.android.com/topic/architecture/recommendations | UI/data/domain separation, state holders, coroutines/Flow, testable repositories |
| Kotlin coroutines on Android | https://developer.android.com/topic/libraries/architecture/coroutines | Structured concurrency and lifecycle-aware scopes |
| Ktor client | https://ktor.io/docs/client-create-and-configure.html | Reuse one `HttpClient`; configure the existing OkHttp engine |
| Ktor requests/JSON | https://ktor.io/docs/client-requests.html and https://ktor.io/docs/client-serialization.html | Suspending requests, `ContentNegotiation`, DTO serialization |
| Ktor timeout/retry | https://ktor.io/docs/client-timeout.html and https://ktor.io/docs/client-request-retry.html | `HttpTimeout`; narrowly bounded `HttpRequestRetry` |
| Ktor testing | https://ktor.io/docs/client-testing.html | `MockEngine` for deterministic transport tests |
| Jetpack Compose | https://developer.android.com/develop/ui/compose/documentation | State, architecture, accessibility, and testing |
| Compose state architecture | https://developer.android.com/develop/ui/compose/state-hoisting | Hoisted immutable UI state and event callbacks |
| Compose UI tests | https://developer.android.com/develop/ui/compose/testing | Semantics-based tests and required test artifacts |
| Compose accessibility semantics | https://developer.android.com/develop/ui/compose/accessibility/semantics | Labels, roles, state descriptions, and test-visible semantics |
| Preferences DataStore | https://developer.android.com/topic/libraries/architecture/datastore | Coroutine/Flow-backed durable settings |
| Android data layer | https://developer.android.com/topic/architecture/data-layer | Repository/data-source boundaries and using DataStore for related preferences |
| Mem0 REST API | https://docs.mem0.ai/api-reference | Server-side REST operations and explicit warning never to expose an API key in client code |
| Mem0 add memory | https://docs.mem0.ai/api-reference/memory/add-memories | Asynchronous add returns `PENDING` plus `event_id`; inference behavior |
| Mem0 search | https://docs.mem0.ai/core-concepts/memory-operations/search | User scoping, `top_k`, threshold, filters, and reranking |
| Mem0 delete | https://docs.mem0.ai/core-concepts/memory-operations/delete | Delete-one and explicitly filtered delete-all semantics |
| Android Gradle Plugin 9.1.1 | https://developer.android.com/build/releases/agp-9-1-0-release-notes | Repository-pinned AGP release and compatibility requirements |
| Kotlin releases | https://kotlinlang.org/docs/releases.html | Current releases and compatibility review before any toolchain upgrade |
| Compose BOM | https://developer.android.com/develop/ui/compose/bom | BOM-based compatible Compose artifact versions |

These URLs are suitable `context_urls` for the eventual architecture entries. The most useful generation context is Ktor serialization/timeout/retry/testing, AccessibilityService lifecycle, Compose state/testing, and Mem0 add/search/delete.

### Verified Versions and Upgrade Guidance

- Repository pins AGP `9.1.1`, Kotlin `2.1.0`, Ktor `2.3.12`, Compose BOM `2025.02.00`, minSdk `34`, compile/target SDK `36`, and Gradle wrapper `9.4.1`.
- As of 2026-07-25, official Kotlin documentation lists `2.4.10` as current, while current Ktor documentation is `3.5.1`. These are newer than the repository versions, but this feature should **not** combine a Kotlin/Ktor major upgrade with security-sensitive memory work. Stay on the pinned versions and create a separate compatibility upgrade task.
- AGP `9.1.1` requires JDK 17 and documents Gradle 9.3.1 as its default/minimum. The project wrapper is compatible/newer, but `app/build.gradle.kts` currently targets Java 11 bytecode. Keep bytecode behavior unchanged for this feature and ensure CI executes Gradle with JDK 17.
- Continue using the Compose BOM rather than assigning versions to individual Compose UI/test artifacts.

### Project Structure Conventions

Keep one Gradle application module and the existing root package. Split by cohesive feature layers, not by new Gradle modules:

```text
app/src/main/java/org/goldenpass/androiduse/
├── IAgent.kt
├── UIAgentAccessibilityService.kt
├── GeminiAgent.kt
├── OpenAIAgent.kt
├── AnthropicAgent.kt
├── SettingsActivity.kt
└── memory/
    ├── domain/
    │   ├── MemoryModels.kt
    │   ├── MemoryGateway.kt
    │   └── MemoryCoordinator.kt
    ├── policy/
    │   ├── MemoryCandidatePolicy.kt
    │   ├── MemoryRetrievalPolicy.kt
    │   └── MemoryContextRenderer.kt
    ├── identity/
    │   ├── AuthenticatedIdentityProvider.kt
    │   └── MemoryScopeFactory.kt
    ├── data/
    │   ├── BackendMemoryGateway.kt
    │   ├── NoOpMemoryGateway.kt
    │   ├── MemoryBackendDtos.kt
    │   ├── MemoryDtoMapper.kt
    │   └── MemorySettingsStore.kt
    ├── orchestration/
    │   └── DefaultMemoryCoordinator.kt
    ├── observability/
    │   └── MemoryStatusReporter.kt
    └── ui/
        ├── MemorySettingsState.kt
        ├── MemorySettingsViewModel.kt
        └── MemorySettingsScreen.kt

app/src/test/java/org/goldenpass/androiduse/memory/
├── policy/
├── orchestration/
├── data/
└── testkit/

app/src/androidTest/java/org/goldenpass/androiduse/memory/ui/
└── MemorySettingsScreenTest.kt

docs/
├── memory-backend-contract.md
└── memory-privacy.md
```

This is a recommended target shape, not a requirement to create one file per line. Small types may be grouped when cohesion remains clear. Transport DTOs stay under `memory/data`; domain types never import Ktor, JSON, Android graphics, accessibility nodes, or provider SDK types.

### Framework Patterns

- **Task orchestration:** `UIAgentAccessibilityService` remains the composition/task boundary. Create a scope and call `beginRun` before the first `getNextAction`; hold one immutable `MemoryContext`; pass it to every provider call; invoke completion only for the existing `"done"` action; put `endRun` in one centralized terminal cleanup function used by max-step, repeated-action, null response, screenshot failure, parse failure, unknown action, interruption, cancellation, and destruction.
- **Concurrency:** Keep the existing service scope for orchestration, cancel its job in `onDestroy`, and perform gateway calls through suspending Ktor APIs. Configure timeouts in the client rather than wrapping/restarting the accessibility loop. A failed search maps to an empty context.
- **Networking/data access:** Use one application-scoped Ktor `HttpClient(OkHttp)` behind `BackendMemoryGateway`. Install `ContentNegotiation` with Kotlin JSON, `HttpTimeout`, and a bounded retry policy. Retry search/list and idempotent writes only for selected transient failures; never retry unauthorized/malformed requests. Use `MockEngine` in transport tests.
- **Authentication middleware:** Do not use a Mem0 token or call `api.mem0.ai` from Android. Inject an `ApplicationBackendSession`/`AuthHeaderProvider` that supplies the app session header per request. Do not serialize `userId` as an authority claim; the backend derives the authoritative user from the session and treats any scope field as correlation/validation only.
- **Configuration:** A non-secret backend base URL may be a product/build configuration value. The Mem0 credential must exist only on the backend. Missing URL or authenticated identity selects `NoOpMemoryGateway`.
- **Compose state:** Hoist a sealed/immutable `MemorySettingsUiState` (`Disabled`, `Loading`, `Empty`, `Content`, `Unavailable`) into a small `ViewModel`. Composables render state and emit events. Use Material 3 `Switch`, lists, dialogs, progress/error content, and semantic labels/state descriptions.
- **Preferences:** Recommendation: add Preferences DataStore for the memory-enabled flag because Android officially recommends it over new SharedPreferences usage and it exposes Flow naturally to Compose. Keep it device-scoped and off by default. Do not store auth tokens, backend responses, memory text, or Mem0 credentials in DataStore. If dependency minimization is prioritized over migration, a dedicated private SharedPreferences file is acceptable but less future-proof.
- **Model adapters:** Change the provider-neutral request boundary to accept structured `MemoryContext` directly (or an `AgentRequest` containing it). Render one canonical delimited block as higher-level prompt context, not a `ChatMessage` and never a user-role message. Adapter tests compare the normalized block across all providers.
- **Observability:** Define a tiny reporter interface with allowlisted scalar fields only: operation, normalized result category, elapsed bucket, retry count, result count, truncation/filter counters, and a non-user run correlation value. Do not pass raw candidate/memory/body/header objects to this API.

### Recommended Backend Contract Decisions

The Android repository consumes its own authenticated gateway, not Mem0's public schema directly:

```text
POST   /v1/assistant-memory/search
POST   /v1/assistant-memory
GET    /v1/assistant-memory
DELETE /v1/assistant-memory/{memoryId}
DELETE /v1/assistant-memory
GET    /v1/assistant-memory/writes/{writeId}
```

- Backend session authentication is mandatory; the backend derives `userId`. Android never chooses another user's scope.
- Search request: `query`, `agentId`, `runId`, and client retrieval limits. Response items should include `id`, `text`, `score`, allowlisted metadata, and preferably a server-issued opaque scope marker so foreign results can be rejected defensively without exposing user IDs.
- Add request: durable `userText`, optional concise `outcome`, `explicitRequest`, allowlisted metadata, `agentId`, and `runId`. Send `Idempotency-Key` derived from the authenticated user binding + stable agent ID + run ID + operation; never from raw text.
- Add response should be either confirmed success with a memory ID, or `202` with opaque `writeId`/`PENDING`. Mem0's current V3 add endpoint is asynchronous and returns an event ID, so R14 should be represented explicitly.
- List should be paginated even if the first UI only requests one page. Delete-all must require an explicit confirmation token/action at the UI and remain backend-filtered to the authenticated user.
- Errors use a small shape such as `{"code":"RATE_LIMITED","retryable":true,"requestId":"opaque"}` with no backend body, credential, provider detail, or memory text.

### Clarifications and Recommendations for Step 4

1. **Ktor versus OkHttp:** Use Ktor with the already configured OkHttp engine. Do not build a second raw OkHttp stack.
2. **Serialization:** Add Ktor content negotiation plus Kotlin serialization JSON artifacts/plugins at the same compatible Ktor/Kotlin line. Purpose-built DTOs are safer and more testable than manual `org.json`.
3. **Dependency injection:** Use constructor injection and a small application composition object/factory. Adding Hilt/Koin is unnecessary.
4. **Authentication:** Define an `AuthenticatedIdentityProvider` and header/session port now. Until the app gains real authentication, return no identity and select disabled/no-op behavior; never synthesize a device ID or use the caller's `userId`.
5. **Toggle:** Persist an off-by-default, device-scoped flag with Preferences DataStore. Disabling blocks task-time search/add but management may remain available when authenticated so the user can delete existing remote memories.
6. **Stable agent ID:** Use a compile-time constant such as `android_assistant`, stable across reinstall/device/account. It identifies the assistant product, not a secret or device. Do not generate/store a random agent ID.
7. **Run IDs:** Use `UUID.randomUUID().toString()` once per task. For settings management, create a fresh operation/correlation run ID; authorization remains user-session based, not run based.
8. **Retrieval defaults:** Start conservatively with maximum 5 memories, score `>= 0.70`, and maximum 2,000 UTF-8 bytes (or an equivalently explicit character budget), ordered by descending score, deduplicated by ID then normalized text. Make values configurable and enforce them again client-side. Treat malformed/non-finite scores and blank text as rejected. Define staleness only if the backend returns a timestamp/expiry; do not invent it client-side.
9. **Conflict handling:** Do not let Android infer which conflicting fact is true. Preserve ranked results within the bound and label them untrusted; the backend should consolidate/conflict-resolve durable memories.
10. **Candidate policy:** Explicitly construct candidates only from the original user task plus a concise outcome produced at `"done"`. Never give policy code a bitmap, UI tree, `conversationHistory`, clipboard, notification, coordinate, or model-thought parameter. Metadata keys are exactly `schema_version`, `source`, `task_outcome_type`, `locale`, and `app_package`, with `source=android_assistant`; drop unknown keys.
11. **Explicit commands:** Detect “remember/forget/don't remember” as structured intent at the task boundary/model action contract, not by scanning all conversation history. A “don't remember” instruction suppresses add. “Forget” resolves through list/search plus explicit user selection/confirmation when ambiguous.
12. **Pending mismatch (R14):** Extend `MemoryResult` with `Pending(writeId: String)` (recommended), or change the gateway so `add` polls within its short budget and returns `Success` only after confirmation. The current declared result algebra cannot truthfully model accepted asynchronous work; adding `Pending` is the clearer contract.
13. **Scope mismatch for management:** Keep `MemoryScope` for compatibility, but document `runId` as operation correlation/idempotency for list/delete; it is not an authorization dimension. A later cleanup may split `AuthenticatedMemoryScope(userId, agentId)` from task/operation IDs.
14. **Timeout/retry defaults:** Recommend a 2-second connect timeout, 3-second request/socket timeout, and at most one retry with jitter for safe/idempotent transient operations. These are initial product defaults, not an SLO; tests should inject the values and a fake delay strategy.
15. **Logging debt discovered:** Existing provider/service code logs model prompts, raw responses, thoughts, task descriptions, and one API key. Memory work must never add such logging, and a separate security hardening issue should remove/redact the existing sensitive logs because they conflict with the PRD's privacy goal.
16. **Testing dependencies:** Add `kotlinx-coroutines-test`, Ktor `MockEngine`, and Compose `ui-test-junit4`/`ui-test-manifest` at versions compatible with the pinned catalog/BOM. Prefer hand-written fakes over adding a mocking framework.

### Configuration Requirements

- Update `gradle/libs.versions.toml` for Ktor content negotiation, Ktor JSON serialization, Ktor mock engine, Kotlin coroutines test, Preferences DataStore, and Compose UI test aliases.
- Update `app/build.gradle.kts` to consume those aliases and configure a non-secret backend URL/default enablement only. Never define a Mem0 key.
- Keep `settings.gradle.kts`, the single `:app` entry, Android manifest AccessibilityService declaration, and version-catalog convention.
- Add backend contract/privacy docs and `local.properties.example` entries only for non-secret development backend URL/configuration. Authentication is supplied at runtime by the application session abstraction.
- Ensure CI/Gradle uses JDK 17 and runs unit, Android instrumentation/Compose, lint, and assemble tasks.

### Best Practices

1. Make privacy boundaries structural: memory candidate APIs accept only approved durable fields, so screen/device objects cannot accidentally reach transport.
2. Treat the backend session as the security boundary and Android validation as defense in depth.
3. Retrieve once per run and cache an immutable bounded context; never couple retries to agent-loop recursion.
4. Centralize all terminal cleanup before adding memory, then prove every existing terminal path with deterministic tests.
5. Keep one canonical untrusted-memory renderer shared by all providers and assert it is never represented as a user message.
6. Model asynchronous writes honestly with pending/confirmed/failed states and an idempotency key.
7. Use a no-op composition when URL or identity is missing, preserving current behavior.
8. Separate domain models, transport DTOs, UI state, and redacted telemetry; never log arbitrary objects from another layer.
9. Keep deletion possible for the authenticated user even when task-time memory use is disabled, and make delete-all explicitly confirmed.
10. Defer unrelated Kotlin/Ktor/toolchain upgrades, but immediately enforce JDK 17 for the already pinned AGP.

---
*Proceeding to Step 4: Data Model Design*
