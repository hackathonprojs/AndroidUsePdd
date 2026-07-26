## Step 6: Dependency Research

**Status:** Research Complete

### Module Context URLs

#### memory_domain_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://kotlinlang.org/docs/sealed-classes.html | sealed_result_modeling |
| https://kotlinlang.org/docs/data-classes.html | immutable_domain_models |

#### memory_observability_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/privacy-and-security/risks/log-info-disclosure | sensitive_log_redaction |

#### memory_config_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/build/gradle-tips | gradle_build_configuration |
| https://docs.gradle.org/current/userguide/version_catalogs.html | version_catalog_configuration |

#### memory_preferences_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/topic/libraries/architecture/datastore | preferences_datastore |
| https://developer.android.com/jetpack/androidx/releases/datastore | datastore_dependency_reference |

#### memory_identity_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/privacy-and-security/security-best-practices | android_security_practices |
| https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/UUID.html | uuid_run_identifiers |

#### memory_policy_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/privacy-and-security/about | privacy_data_minimization |
| https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html | allowlist_validation |

#### memory_transport_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://ktor.io/docs/client-requests.html | ktor_http_requests |
| https://ktor.io/docs/client-serialization.html | ktor_json_dtos |
| https://ktor.io/docs/bearer-client.html | ktor_bearer_auth |
| https://ktor.io/docs/client-timeout.html | ktor_short_timeouts |
| https://ktor.io/docs/client-request-retry.html | ktor_bounded_retries |
| https://ktor.io/docs/client-testing.html | ktor_mock_engine_tests |

#### memory_coordinator_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://kotlinlang.org/docs/shared-mutable-state-and-concurrency.html | concurrency_safe_run_state |
| https://kotlinlang.org/docs/cancellation-and-timeouts.html | cancellation_and_cleanup |
| https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.sync/-mutex/ | coroutine_mutex |

#### memory_prompt_contract_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://platform.openai.com/docs/guides/text?api-mode=responses | instruction_role_precedence |
| https://ai.google.dev/gemini-api/docs/prompting-strategies | prompt_instruction_boundaries |

#### gemini_memory_adapter_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://ai.google.dev/gemini-api/docs/text-generation | gemini_system_instruction |
| https://ai.google.dev/gemini-api/docs/libraries | gemini_android_sdk_status |

#### openai_memory_adapter_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://platform.openai.com/docs/api-reference/responses/create | openai_responses_instructions |
| https://platform.openai.com/docs/guides/text?api-mode=responses | openai_developer_messages |

#### anthropic_memory_adapter_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://platform.claude.com/docs/en/api/messages | anthropic_messages_system_prompt |
| https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/system-prompts | anthropic_system_prompt_guidance |

#### memory_management_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/topic/architecture/ui-layer | immutable_ui_state |
| https://developer.android.com/topic/libraries/architecture/viewmodel | viewmodel_state_holder |
| https://developer.android.com/topic/architecture/ui-layer/events | user_action_state_updates |

#### memory_settings_ui_Compose.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/develop/ui/compose/state | compose_state_hoisting |
| https://developer.android.com/develop/ui/compose/lists | compose_memory_list |
| https://developer.android.com/develop/ui/compose/components/dialog | delete_all_confirmation |
| https://developer.android.com/develop/ui/compose/accessibility | compose_accessibility_semantics |

#### memory_composition_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/training/dependency-injection/manual | manual_dependency_injection |
| https://developer.android.com/topic/architecture/recommendations | android_architecture_recommendations |

#### accessibility_memory_orchestration_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/reference/android/accessibilityservice/AccessibilityService | accessibility_service_lifecycle |
| https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/cancel.html | lifecycle_scope_cancellation |
| https://kotlinlang.org/docs/exception-handling.html | coroutine_failure_isolation |

#### settings_memory_navigation_Compose.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/develop/ui/compose/navigation | compose_navigation |
| https://developer.android.com/guide/navigation/testing/compose | navigation_testing |

#### memory_testkit_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/ | coroutine_test_scheduler |
| https://ktor.io/docs/client-testing.html | mock_http_engine |
| https://developer.android.com/training/testing/fundamentals | android_test_doubles |

#### memory_contract_tests_Kotlin.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/training/testing/local-tests | android_local_unit_tests |
| https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/ | deterministic_coroutine_tests |
| https://ktor.io/docs/client-testing.html | transport_contract_tests |

#### memory_ui_tests_Compose.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/develop/ui/compose/testing | compose_ui_testing |
| https://developer.android.com/guide/components/activities/testing | activity_compose_tests |
| https://developer.android.com/guide/navigation/testing/compose | settings_navigation_tests |

#### memory_backend_contract_Markdown.prompt
| URL | Purpose |
|-----|---------|
| https://spec.openapis.org/oas/latest.html | openapi_contract_structure |
| https://www.rfc-editor.org/rfc/rfc9110.html | http_status_semantics |
| https://www.rfc-editor.org/rfc/rfc6750.html | bearer_token_contract |
| https://www.ietf.org/archive/id/draft-ietf-httpapi-idempotency-key-header-07.html | idempotency_key_contract |

#### memory_privacy_setup_Markdown.prompt
| URL | Purpose |
|-----|---------|
| https://developer.android.com/privacy-and-security/about | android_privacy_guidance |
| https://developer.android.com/privacy-and-security/risks/log-info-disclosure | never_log_sensitive_data |
| https://developer.android.com/privacy-and-security/security-best-practices | secure_setup_guidance |

### Summary
- Total modules: 22
- Total context URLs found: 58
- Modules with no relevant docs: none

### Implementation Recommendations Confirmed by Research
- Prefer the repository's existing Ktor client if it is already wired: its official plugins directly cover bearer authentication, DTO serialization, short request/connect timeouts, conditional single retries, cancellation, and deterministic `MockEngine` tests.
- Use the repository's existing preference facility; if none exists, Preferences DataStore is the recommended Android implementation for the off-by-default toggle.
- Keep memory context in each provider's system/developer instruction area, never in user chat history. Gemini, OpenAI, and Anthropic all expose an explicit higher-priority instruction channel.
- Own service work with a cancellable coroutine scope and clear run state in terminal `finally`/service-destruction paths, consistent with `AccessibilityService` lifecycle and structured-concurrency guidance.
- Model the management screen as immutable UI state in a `ViewModel`, with hoisted Compose events and an explicit `AlertDialog` confirmation for delete-all.
- Keep secrets out of Android build configuration and logs. Only the non-secret application-backend URL belongs in Android configuration; authorization comes from the application session hook, while Mem0 credentials remain server-side.

---
*Proceeding to Step 7: Generate*
