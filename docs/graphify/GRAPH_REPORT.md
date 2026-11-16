# Graph Report - therAIpist  (2026-11-16)

## Corpus Check
- 221 files · ~347,564 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 10 file(s) not represented in the graph (top: (none) 2, .ini 1, .jsonl 1)

## Summary
- 2812 nodes · 7211 edges · 135 communities (101 shown, 34 thin omitted)
- Extraction: 87% EXTRACTED · 13% INFERRED · 0% AMBIGUOUS · INFERRED: 923 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- AutoBackupService
- cytoscape.min.js
- PINService
- BackupRestorePlan
- AgentContext
- NarrativeView
- test_memory.py
- MemoryService
- SessionModel
- LocalModelService
- chat_service.py
- SpeechService
- sqlalchemy_ext_asyncio
- SettingsView
- ConversationCompactorTests
- schemas.py
- DashboardView.swift
- OnboardingView.swift
- HuggingFaceModelService
- OpenRouterModel
- ChatService
- AgentContext
- dreams.py
- View
- database.py
- asyncio
- GraphNodeModel
- SafetyServiceTests
- LocalLLMEngine
- VoiceConversationController
- MockLLM
- Session
- .chat()
- GraphService
- insights.py
- .buildIncremental()
- GraphExportServiceTests
- SwiftData
- notes.py
- SelfwardDesktop
- graphify_pipeline.py
- InsightCaptureServiceTests
- QdrantVectorStore
- ChatService
- ChatView
- Float
- NoteModel
- .processMessage()
- asyncio
- SwiftUI
- Codable
- .promoteIfValuable()
- VoiceTranscriptTests
- .add_node()
- .makeInMemoryContainer()
- SpiritualTradition
- api/voice.py
- asyncio
- String
- GraphVisualizationSheet
- GraphVisualizationView
- test_dreams.py
- String
- .recallRelevant()
- .trendSummary()
- LLMProvider
- PersonaKind
- .classifyHTTPFailure()
- .ephemeralDefaults()
- XCTestCase
- TTSCoordinator
- DreamModel
- LLMSending
- Persona
- BackupFolderPicker
- .body
- Foundation
- LLMError
- base
- .schedule()
- ModelServiceTests
- test_notes.py
- env.py
- STTProvider
- DashboardService
- ActiveImaginationTests
- GraphUIService
- CodingKeys
- AppleFoundationEngine
- dashboard.py
- AggregatedGraph
- Selfward
- CompanionPersonality
- .restore()
- test_auth.py
- DashboardView
- test_graph_ui.py
- test_safety.py
- TherapyService
- CompanionGender
- FlowLayout
- qdrant
- project.yml
- SelfwardTests
- properties
- .classify()
- EmbeddingService
- ChatView.swift
- DashboardSheet
- test_dashboard.py
- test_sessions.py
- .get_modality_prompt()
- VoiceService
- TTSKeyProvider
- SpiritualPersonaTests
- test_chat.py
- packages
- GraphExportService
- VoiceStatusBar
- options
- Phase
- test_safety_enforcement.py
- .get_session_graph()
- sources
- DreamService
- PackageDescription
- therapist

## God Nodes (most connected - your core abstractions)
1. `SessionModel` - 145 edges
2. `ChatService` - 50 edges
3. `GraphService` - 46 edges
4. `LocalModelService` - 46 edges
5. `AgentContext` - 44 edges
6. `SwiftData` - 39 edges
7. `MockLLM` - 39 edges
8. `Base` - 37 edges
9. `ChatService` - 35 edges
10. `MemoryService` - 34 edges

## Surprising Connections (you probably didn't know these)
- `TestQdrantVectorStore` --uses--> `Settings`  [INFERRED]
  tests/test_vector_store.py → app/core/config.py
- `db_session()` --uses--> `Base`  [INFERRED]
  tests/conftest.py → app/models/base.py
- `db_session()` --uses--> `Base`  [INFERRED]
  tests/test_insights.py → app/models/base.py
- `db_session()` --uses--> `Base`  [INFERRED]
  tests/test_memory.py → app/models/base.py
- `db_session()` --uses--> `Base`  [INFERRED]
  tests/test_therapy.py → app/models/base.py

## Import Cycles
- None detected.

## Communities (135 total, 34 thin omitted)

### Community 0 - "AutoBackupService"
Cohesion: 0.05
Nodes (23): AutoBackupConfig, AutoBackupError, .errorDescription, noAutoBackupsFound, noFolderChosen, AutoBackupService, .decoder, .encoder (+15 more)

### Community 1 - "cytoscape.min.js"
Cohesion: 0.05
Nodes (58): a(), Ao(), b(), Ba(), cs(), d(), dc(), ds() (+50 more)

### Community 2 - "PINService"
Cohesion: 0.05
Nodes (29): KeychainLockoutStore, State, PINAttemptResult, incorrect, lockedOut, success, PINLockout, .isLockedOut (+21 more)

### Community 3 - "BackupRestorePlan"
Cohesion: 0.09
Nodes (17): CommonCrypto, CryptoKit, BackupCrypto, BackupPayload, MessageSnapshot, MoodSnapshot, SessionSnapshot, BackupPlanner (+9 more)

### Community 4 - "AgentContext"
Cohesion: 0.12
Nodes (22): AgentContext, AgentResult, TherapyAgent, CrisisAgent, AgentOrchestrator, AdlerianAgent, DBTAgent, IntegrativeAgent (+14 more)

### Community 5 - "NarrativeView"
Cohesion: 0.05
Nodes (26): .body, .body, .body, MarkdownText, .attributed, .body, Theme, .narrativeBackground (+18 more)

### Community 6 - "test_memory.py"
Cohesion: 0.06
Nodes (17): Settings, cosine_similarity(), get_vector_store(), InMemoryVectorStore, reset_vector_store(), SearchResult, VectorStore, cleanup_vector_store() (+9 more)

### Community 7 - "MemoryService"
Cohesion: 0.08
Nodes (21): consolidate(), get_memory_service(), list_episodic(), list_procedural(), list_semantic(), search_memories(), store_procedural(), store_semantic() (+13 more)

### Community 8 - "SessionModel"
Cohesion: 0.09
Nodes (17): SessionModel, .modelLabel, .resolvedModel, .resolvedProvider, InsightResult, InsightService, ArchivedSessionsView, .body (+9 more)

### Community 9 - "LocalModelService"
Cohesion: 0.10
Nodes (22): HFModel, HFSibling, LocalModel, LocalModelService, .availableModels, .huggingFaceModels, .modelsDirectory, .downloadedLocalModels (+14 more)

### Community 10 - "chat_service.py"
Cohesion: 0.10
Nodes (12): health_check(), HealthResponse, ChatMessage, ChatResult, LLMProvider, get_provider(), OllamaProvider, OpenRouterProvider (+4 more)

### Community 11 - "SpeechService"
Cohesion: 0.07
Nodes (12): SpeechService, .body, .onDeviceSection, VoicePickerView, .body, .defaultVoices, .enhancedVoices, .premiumVoices (+4 more)

### Community 12 - "sqlalchemy_ext_asyncio"
Cohesion: 0.20
Nodes (10): Base, GraphEdge, GraphNode, EpisodicMemory, ProceduralMemory, SemanticMemory, VoiceRecording, AgentService (+2 more)

### Community 13 - "SettingsView"
Cohesion: 0.07
Nodes (17): AboutYouSettingsView, .body, EncryptedBackupDocument, .readableContentTypes, KeysAndProvidersSettingsView, .body, PersonasSettingsView, PrivacySettingsView (+9 more)

### Community 14 - "ConversationCompactorTests"
Cohesion: 0.11
Nodes (4): ConversationCompactor, StoredState, text, ConversationCompactorTests

### Community 15 - "schemas.py"
Cohesion: 0.10
Nodes (31): get_agent_service(), list_agents(), route_message(), get_mode_service(), AgentResponse, AgentRouteResponse, GlobalDashboardResponse, GraphConnectionResponse (+23 more)

### Community 16 - "DashboardView.swift"
Cohesion: 0.10
Nodes (25): Charts, GlobalMemoryModel, .body, FlowTagView, .body, GlobalMemoriesListView, .body, .filtered (+17 more)

### Community 17 - "OnboardingView.swift"
Cohesion: 0.09
Nodes (31): AboutYouStep, .body, APIKeyStep, .body, BulletRow, BulletRow2, .body, .body (+23 more)

### Community 18 - "HuggingFaceModelService"
Cohesion: 0.08
Nodes (14): DownloadProgressDelegate, HuggingFaceModelService, LocalModelKind, appleFoundation, gguf, LocalModelTemplate, chatML, gemma (+6 more)

### Community 19 - "OpenRouterModel"
Cohesion: 0.09
Nodes (20): ModelPricing, ModelService, .freeModels, .paidModels, ModelsResponse, OpenRouterArchitecture, CodingKeys, inputModalities (+12 more)

### Community 20 - "ChatService"
Cohesion: 0.12
Nodes (14): chat(), get_chat_history(), create_session(), delete_session(), get_session(), list_sessions(), update_session(), ChatRequest (+6 more)

### Community 21 - "AgentContext"
Cohesion: 0.14
Nodes (16): AdlerianAgent, .name, AgentContext, AgentOrchestrator, .agentNames, AgentResult, CrisisAgent, .name (+8 more)

### Community 22 - "dreams.py"
Cohesion: 0.14
Nodes (16): analyze_dream(), create_dream(), delete_dream(), extract_symbols(), get_dream(), get_dream_service(), json_loads(), list_dreams() (+8 more)

### Community 23 - "View"
Cohesion: 0.11
Nodes (13): AnimatedEmptyState, BadgePill, .body, GradientHeader, PersonaAvatar, RoundedCorner, TagCapsule, .body (+5 more)

### Community 24 - "database.py"
Cohesion: 0.10
Nodes (12): get_events(), get_safety_service(), get_summary(), get_progress(), get_therapy_service(), suggest_intervention(), get_db(), init_db() (+4 more)

### Community 25 - "asyncio"
Cohesion: 0.14
Nodes (3): TestExtraction, TestGraphChatIntegration, TestGraphNodeOperations

### Community 26 - "GraphNodeModel"
Cohesion: 0.16
Nodes (6): GraphNodeModel, GraphService, EdgeSpec, Extraction, NodeSpec, GraphServiceTests

### Community 27 - "SafetyServiceTests"
Cohesion: 0.13
Nodes (4): CrisisResources, Resource, SafetyService, SafetyServiceTests

### Community 28 - "LocalLLMEngine"
Cohesion: 0.11
Nodes (9): LocalLLMEngine, LocalLLMError, busy, .errorDescription, loadFailed, notLoaded, timeout, LocalLLMEngineTests (+1 more)

### Community 29 - "VoiceConversationController"
Cohesion: 0.15
Nodes (3): VoiceConversationController, .silenceInterval, VoiceUtterance

### Community 30 - "MockLLM"
Cohesion: 0.14
Nodes (6): ChatServiceCompactionTests, MockLLM, Error, keyDerivationFailed, malformed, sealFailed

### Community 31 - "Session"
Cohesion: 0.22
Nodes (16): get_mode(), set_mode(), Session, ModeService, test_get_mode_default(), test_get_mode_not_found(), test_resolve_provider_auto(), test_resolve_provider_cloud() (+8 more)

### Community 32 - ".chat()"
Cohesion: 0.14
Nodes (6): Message, GlobalMemory, SafetyEvent, GlobalMemoryService, _is_negated(), SafetyService

### Community 33 - "GraphService"
Cohesion: 0.16
Nodes (16): create_edge(), create_node(), extract(), get_connections(), get_graph_service(), get_node(), get_patterns(), get_session_graph() (+8 more)

### Community 34 - "insights.py"
Cohesion: 0.18
Nodes (17): _build_summary(), get_adlerian_insights(), get_all_insights(), get_cycles(), get_dbt_recommendations(), get_insight_service(), get_shadow_observations(), refresh_insights() (+9 more)

### Community 35 - ".buildIncremental()"
Cohesion: 0.19
Nodes (4): MessageModel, NarrativeService, Source, NarrativeServiceTests

### Community 37 - "SwiftData"
Cohesion: 0.18
Nodes (3): Selfward, SwiftData, XCTest

### Community 38 - "notes.py"
Cohesion: 0.15
Nodes (10): create_note(), delete_note(), get_note_service(), list_notes(), update_note(), Note, NoteCreate, NoteResponse (+2 more)

### Community 39 - "SelfwardDesktop"
Cohesion: 0.15
Nodes (6): SelfwardDesktop, run(), run(), run(), create(), run()

### Community 40 - "graphify_pipeline.py"
Cohesion: 0.11
Nodes (8): test_delete_recording(), test_delete_recording_not_found(), test_list_recordings(), test_list_recordings_empty(), test_upload_audio(), test_upload_cleans_up_file(), test_voice_chat(), test_voice_chat_session_not_found()

### Community 41 - "InsightCaptureServiceTests"
Cohesion: 0.14
Nodes (3): DreamCandidate, InsightCaptureService, InsightCaptureServiceTests

### Community 42 - "QdrantVectorStore"
Cohesion: 0.14
Nodes (3): QdrantVectorStore, TestInMemoryVectorStore, TestQdrantVectorStore

### Community 43 - "ChatService"
Cohesion: 0.17
Nodes (4): ChatService, ChatResult, LocalPromptOverflow, ChatServiceE2ETests

### Community 44 - "ChatView"
Cohesion: 0.14
Nodes (6): ChatView, .body, .hasActiveCrisis, .isBusy, .modelLabel, .persona

### Community 45 - "Float"
Cohesion: 0.17
Nodes (6): GraphEdgeModel, Float, VectorStore, EdgesListView, .body, .filtered

### Community 46 - "NoteModel"
Cohesion: 0.18
Nodes (7): NoteModel, NoteService, NoteDetailView, .body, NotesListView, .body, .sorted

### Community 48 - "asyncio"
Cohesion: 0.17
Nodes (4): TestBuildContext, TestGenerateInsights, TestInsightsAPI, TestParseInsights

### Community 49 - "SwiftUI"
Cohesion: 0.12
Nodes (12): AVFoundation, ContentView, .body, SessionRow, .body, .personaKind, NewSessionView, .body (+4 more)

### Community 50 - "Codable"
Cohesion: 0.27
Nodes (14): AnthropicContentBlock, AnthropicMessage, AnthropicRequest, AnthropicResponse, AnthropicUsage, CrisisPattern, EmbeddingData, EmbeddingRequest (+6 more)

### Community 53 - ".add_node()"
Cohesion: 0.18
Nodes (3): TestGraphEdgeOperations, TestThemesAndPatterns, TestCycleDetection

### Community 55 - "SpiritualTradition"
Cohesion: 0.11
Nodes (14): SpiritualTradition, buddhist, christian, hindu, .id, interfaith, islamic, jewish (+6 more)

### Community 56 - "api/voice.py"
Cohesion: 0.20
Nodes (6): delete_recording(), get_voice_service(), list_recordings(), upload_audio(), voice_chat(), VoiceService

### Community 58 - "String"
Cohesion: 0.24
Nodes (5): MemoryModel, MoodEntryModel, NarrativeDocument, SafetyEventModel, VoiceRecordingModel

### Community 59 - "GraphVisualizationSheet"
Cohesion: 0.18
Nodes (8): GraphVisualizationSheet, .body, NodeConnectionsSheet, .body, Connection, .connections, ShareSheet, WebKit

### Community 61 - "test_dreams.py"
Cohesion: 0.21
Nodes (16): test_analyze_dream(), test_analyze_dream_not_found(), test_analyze_dream_provider_error(), test_create_dream(), test_delete_dream(), test_delete_dream_not_found(), test_dream_custom_date(), test_dream_date_default() (+8 more)

### Community 62 - "String"
Cohesion: 0.29
Nodes (3): LLMMessage, LLMService, LLMStreaming

### Community 64 - ".trendSummary()"
Cohesion: 0.21
Nodes (5): MoodStore, MoodCheckInCard, .body, .recentDaily, MoodDayAverage

### Community 65 - "LLMProvider"
Cohesion: 0.12
Nodes (16): LLMProvider, anthropic, .baseURL, deepseek, .displayName, .exampleModelID, groq, .id (+8 more)

### Community 66 - "PersonaKind"
Cohesion: 0.12
Nodes (13): PersonaKind, .avatarAssetName, .blurb, companion, .defaultName, .fallbackLabel, .icon, .id (+5 more)

### Community 69 - "XCTestCase"
Cohesion: 0.15
Nodes (3): NarrativeTests, OpenRouterModelFilterTests, BackupPayloadTests

### Community 70 - "TTSCoordinator"
Cohesion: 0.24
Nodes (4): TTSCoordinator, .isSpeaking, PrefetchedSentence, .provider

### Community 71 - "DreamModel"
Cohesion: 0.23
Nodes (8): DreamModel, DreamDetailView, .body, .feelings, .symbols, DreamsListView, .body, .sorted

### Community 73 - "Persona"
Cohesion: 0.25
Nodes (3): Persona, .displayName, TherapyService

### Community 75 - ".body"
Cohesion: 0.19
Nodes (9): AppRootView, .body, RootTabView, .body, SelfwardApp, .body, DashboardTabView, SettingsTabView (+1 more)

### Community 76 - "Foundation"
Cohesion: 0.18
Nodes (4): BackupKit, Foundation, BadgeBackfillService, UserNotifications

### Community 77 - "LLMError"
Cohesion: 0.14
Nodes (11): BYOKLLMKit, LLMError, apiError, contextLengthExceeded, emptyResponse, .errorDescription, localModelLoadFailed, localModelNotDownloaded (+3 more)

### Community 78 - "base"
Cohesion: 0.14
Nodes (14): ASSETCATALOG_COMPILER_APPICON_NAME, BUNDLE_LOADER, CODE_SIGN_STYLE, CURRENT_PROJECT_VERSION, DEVELOPMENT_TEAM, ENABLE_PREVIEWS, GENERATE_INFOPLIST_FILE, INFOPLIST_FILE (+6 more)

### Community 81 - "test_notes.py"
Cohesion: 0.35
Nodes (11): test_create_journal_entry(), test_create_note_invalid_type(), test_create_session_note(), test_delete_note(), test_delete_note_not_found(), test_list_notes(), test_list_notes_empty_session(), test_note_types_defined() (+3 more)

### Community 82 - "env.py"
Cohesion: 0.17
Nodes (3): do_run_migrations(), run_migrations_online(), upgrade()

### Community 83 - "STTProvider"
Cohesion: 0.26
Nodes (4): get_stt_provider(), STTProvider, TranscriptResult, MockSTTProvider

### Community 84 - "DashboardService"
Cohesion: 0.33
Nodes (3): DashboardService, GlobalDashboard, SessionDashboard

### Community 86 - "GraphUIService"
Cohesion: 0.24
Nodes (5): get_graph_ui_service(), get_stats(), get_timeline(), get_visualization(), GraphUIService

### Community 87 - "CodingKeys"
Cohesion: 0.17
Nodes (11): CodingKeys, maxTokens, messages, model, system, CodingKeys, inputTokens, outputTokens (+3 more)

### Community 88 - "AppleFoundationEngine"
Cohesion: 0.23
Nodes (8): FoundationModels, AppleFoundationEngine, .isAvailable, .statusLabel, AppleFoundationError, .errorDescription, unavailable, appleFoundationModelAvailable()

### Community 89 - "dashboard.py"
Cohesion: 0.29
Nodes (4): get_dashboard_service(), get_global_dashboard(), get_session_dashboard(), DashboardService

### Community 90 - "AggregatedGraph"
Cohesion: 0.35
Nodes (4): AggregatedEdge, AggregatedGraph, AggregatedNode, GraphVisualizationSheetTests

### Community 91 - "Selfward"
Cohesion: 0.18
Nodes (11): package, product, buildPhase, path, dependencies, deploymentTarget, platform, resources (+3 more)

### Community 92 - "CompanionPersonality"
Cohesion: 0.18
Nodes (11): CompanionPersonality, bold, calm, cheerful, deep, .id, .label, machiavelli (+3 more)

### Community 94 - "test_auth.py"
Cohesion: 0.33
Nodes (6): api_key(), test_auth_disabled_allows_request(), test_bearer_key_accepted(), test_missing_key_is_rejected(), test_wrong_key_rejected(), test_x_api_key_accepted()

### Community 95 - "DashboardView"
Cohesion: 0.22
Nodes (10): .body, DashboardView, .allDreams, .allEdges, .allMemories, .allNodes, .allNotes, .globalMemories (+2 more)

### Community 96 - "test_graph_ui.py"
Cohesion: 0.36
Nodes (8): test_stats_degree_distribution(), test_stats_empty(), test_stats_with_data(), test_timeline_empty(), test_timeline_with_data(), test_visualization_colors_and_shapes(), test_visualization_empty(), test_visualization_with_data()

### Community 97 - "test_safety.py"
Cohesion: 0.36
Nodes (8): test_boundary_detection(), test_crisis_detection_in_chat(), test_crisis_detection_multiple_patterns(), test_normal_chat_still_works_with_safety(), test_normal_message_no_crisis(), test_referral_logged(), test_safety_events_empty(), test_safety_summary()

### Community 98 - "TherapyService"
Cohesion: 0.31
Nodes (4): TherapyService, db_session(), graph_service(), therapy_service()

### Community 99 - "CompanionGender"
Cohesion: 0.22
Nodes (8): CompanionGender, feminine, .id, .label, masculine, nonbinary, .promptLine, unspecified

### Community 101 - "qdrant"
Cohesion: 0.22
Nodes (8): image, ports, volumes, services, qdrant, version, volumes, qdrant_data

### Community 102 - "project.yml"
Cohesion: 0.22
Nodes (8): name, schemes, Selfward, test, settings, targets, gatherCoverageData, targets

### Community 103 - "SelfwardTests"
Cohesion: 0.22
Nodes (9): targets, target, build, dependencies, deploymentTarget, platform, settings, type (+1 more)

### Community 104 - "properties"
Cohesion: 0.22
Nodes (9): path, properties, NSMicrophoneUsageDescription, NSSpeechRecognitionUsageDescription, UILaunchScreen, UISupportedInterfaceOrientations, UISupportedInterfaceOrientations~ipad, info (+1 more)

### Community 106 - "EmbeddingService"
Cohesion: 0.28
Nodes (3): EmbeddingService, .isAvailable, NaturalLanguage

### Community 107 - "ChatView.swift"
Cohesion: 0.25
Nodes (7): CapturedBadgeRow, .body, CrisisBanner, .body, MessageBubble, .body, .hasBadges

### Community 108 - "DashboardSheet"
Cohesion: 0.22
Nodes (9): DashboardSheet, dreams, edges, globalMemories, graphMap, .id, memories, nodes (+1 more)

### Community 109 - "test_dashboard.py"
Cohesion: 0.39
Nodes (7): test_global_dashboard_empty(), test_global_dashboard_recent_notes(), test_global_dashboard_tracks_graph_data(), test_global_dashboard_with_data(), test_session_dashboard_empty(), test_session_dashboard_summary_fields(), test_session_dashboard_with_data()

### Community 110 - "test_sessions.py"
Cohesion: 0.50
Nodes (6): test_create_session(), test_delete_session(), test_get_session(), test_get_session_not_found(), test_list_sessions(), test_update_session()

### Community 113 - "TTSKeyProvider"
Cohesion: 0.25
Nodes (7): Combine, TTSKeyProvider, .displayName, elevenlabs, .keychainKey, .keyHint, VoiceLoopKit

### Community 115 - "test_chat.py"
Cohesion: 0.54
Nodes (5): test_chat_consolidates_memories(), test_chat_recalls_memories(), test_chat_session_not_found(), test_chat_with_history(), test_get_chat_history()

### Community 116 - "packages"
Cohesion: 0.29
Nodes (7): exactVersion, url, from, url, packages, LLM, OnDeviceKit

### Community 118 - "VoiceStatusBar"
Cohesion: 0.29
Nodes (5): VoiceStatusBar, .body, .icon, .label, .tint

### Community 119 - "options"
Cohesion: 0.33
Nodes (6): iOS, options, bundleIdPrefix, createIntermediateGroups, deploymentTarget, xcodeVersion

### Community 120 - "Phase"
Cohesion: 0.40
Nodes (5): Phase, idle, listening, speaking, thinking

### Community 121 - "test_safety_enforcement.py"
Cohesion: 0.60
Nodes (3): test_boundary_response_is_filtered(), test_crisis_resource_message_consistent(), test_negation_is_not_crisis()

### Community 123 - "sources"
Cohesion: 0.50
Nodes (4): sources, sources, excludes, path

## Knowledge Gaps
- **210 isolated node(s):** `PackageDescription`, `CryptoKit`, `CommonCrypto`, `sealFailed`, `malformed` (+205 more)
  These have ≤1 connection - possible missing edges. (Counts symbols only; 585 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **34 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `SessionModel` connect `SessionModel` to `AutoBackupService`, `DashboardView.swift`, `View`, `GraphNodeModel`, `SafetyServiceTests`, `MockLLM`, `.buildIncremental()`, `GraphExportServiceTests`, `InsightCaptureServiceTests`, `ChatService`, `ChatView`, `Float`, `NoteModel`, `.processMessage()`, `SwiftUI`, `.makeInMemoryContainer()`, `String`, `GraphVisualizationSheet`, `.recallRelevant()`, `PersonaKind`, `.ephemeralDefaults()`, `DreamModel`, `LLMSending`, `DashboardService`, `.restore()`, `DashboardView`, `VoiceService`?**
  _High betweenness centrality (0.065) - this node is a cross-community bridge._
- **Are the 45 inferred relationships involving `SessionModel` (e.g. with `.buildIncremental()` and `.restore()`) actually correct?**
  _`SessionModel` has 45 INFERRED edges - model-reasoned connections that need verification._
- **What connects `PackageDescription`, `CryptoKit`, `CommonCrypto` to the rest of the system?**
  _210 weakly-connected nodes found - possible missing edges._
- **Should `AutoBackupService` be split into smaller, more focused modules?**
  _Cohesion score 0.05362614913176711 - nodes in this community are weakly interconnected._
- **Why does `Foundation` connect `Foundation` to `AutoBackupService`, `PINService`, `BackupRestorePlan`, `SessionModel`, `HuggingFaceModelService`, `OpenRouterModel`, `AgentContext`, `GraphNodeModel`, `LocalLLMEngine`, `.buildIncremental()`, `SwiftData`, `InsightCaptureServiceTests`, `Float`, `NoteModel`, `SwiftUI`, `Codable`, `String`, `String`, `.recallRelevant()`, `PersonaKind`, `Persona`, `LLMError`, `DashboardService`, `AppleFoundationEngine`, `AggregatedGraph`, `EmbeddingService`, `TTSKeyProvider`, `DreamService`?**
  _High betweenness centrality (0.046) - this node is a cross-community bridge._
- **Are the 31 inferred relationships involving `ChatService` (e.g. with `AgentOrchestrator` and `.testAssistantBubbleIsBadgedWithCapturedInsights()`) actually correct?**
  _`ChatService` has 31 INFERRED edges - model-reasoned connections that need verification._
- **Should `cytoscape.min.js` be split into smaller, more focused modules?**
  _Cohesion score 0.05067920585161965 - nodes in this community are weakly interconnected._