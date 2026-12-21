# Graph Report - therAIpist  (2026-12-21)

## Corpus Check
- 221 files · ~350,555 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 10 file(s) not represented in the graph (top: (none) 2, .ini 1, .jsonl 1)

## Summary
- 2812 nodes · 7215 edges · 147 communities (106 shown, 41 thin omitted)
- Extraction: 87% EXTRACTED · 13% INFERRED · 0% AMBIGUOUS · INFERRED: 923 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- cytoscape.min.js
- PINService
- BackupRestorePlan
- AgentContext
- vector_store.py
- MemoryService
- sqlalchemy_ext_asyncio
- SpeechService
- ChatMessage
- .processMessage()
- ConversationCompactorTests
- SessionModel
- OnboardingView.swift
- database.py
- LocalModelService
- schemas.py
- AgentContext
- dreams.py
- String
- AutoBackupService
- ChatService
- asyncio
- SettingsView
- GraphNodeModel
- OpenRouterModel
- .get()
- SafetyServiceTests
- Session
- DashboardView.swift
- .makeInMemoryContainer()
- LocalLLMEngine
- Error
- ChatView
- GraphService
- insights.py
- .buildIncremental()
- SwiftData
- notes.py
- .chat()
- View
- SelfwardDesktop
- graphify_pipeline.py
- String
- NarrativeView
- SwiftUI
- VoiceConversationController
- asyncio
- InsightCaptureServiceTests
- providers/__init__.py
- Codable
- .promoteIfValuable()
- InsightService
- VoiceTranscriptTests
- GraphVisualizationView
- .add_node()
- SpiritualTradition
- .body
- api/voice.py
- asyncio
- KeychainService
- String
- pytest
- test_dreams.py
- Theme
- String
- .recallRelevant()
- LLMProvider
- PersonaKind
- GraphExportServiceTests
- .classifyHTTPFailure()
- .ephemeralDefaults()
- TTSCoordinator
- DreamModel
- Persona
- Foundation
- LLMError
- Float
- base
- NewSessionView
- ModelServiceTests
- test_notes.py
- env.py
- graph_ui.py
- DownloadProgressDelegate
- DashboardService
- ActiveImaginationTests
- BackupFolderPicker
- test_insights.py
- CodingKeys
- AppleFoundationEngine
- AggregatedGraph
- LocalModelService.swift
- .restore()
- ModelPickerView
- Selfward
- .graphML()
- CompanionPersonality
- XCTestCase
- GraphVisualizationSheet
- test_auth.py
- DashboardService
- LLMSending
- .schedule()
- FakeKeychain
- test_graph_ui.py
- test_safety.py
- CompanionGender
- FlowLayout
- qdrant
- project.yml
- SelfwardTests
- properties
- .classify()
- EmbeddingService
- NarrativeExportService
- NoteService
- DashboardSheet
- test_dashboard.py
- test_sessions.py
- TherapyService
- .get_modality_prompt()
- VoiceService
- TTSKeyProvider
- Identifiable
- packages
- NarrativeTests
- options
- LocalModelServiceCatalogTests
- CodingKeys
- VoiceStatusBar
- OpenRouterModelFilterTests
- AutoBackupError
- Phase
- NSObject
- .get_session_graph()
- sources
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
  tests/test_therapy.py → app/models/base.py
- `TestGraphNodeOperations` --uses--> `GraphNode`  [INFERRED]
  tests/test_graph.py → app/models/graph.py

## Import Cycles
- None detected.

## Communities (147 total, 41 thin omitted)

### Community 0 - "cytoscape.min.js"
Cohesion: 0.05
Nodes (58): a(), Ao(), b(), Ba(), cs(), d(), dc(), ds() (+50 more)

### Community 1 - "PINService"
Cohesion: 0.05
Nodes (29): KeychainLockoutStore, State, PINAttemptResult, incorrect, lockedOut, success, PINLockout, .isLockedOut (+21 more)

### Community 2 - "BackupRestorePlan"
Cohesion: 0.09
Nodes (17): CommonCrypto, CryptoKit, BackupCrypto, BackupPayload, MessageSnapshot, MoodSnapshot, SessionSnapshot, BackupPlanner (+9 more)

### Community 3 - "AgentContext"
Cohesion: 0.12
Nodes (22): AgentContext, AgentResult, TherapyAgent, CrisisAgent, AgentOrchestrator, AdlerianAgent, DBTAgent, IntegrativeAgent (+14 more)

### Community 4 - "vector_store.py"
Cohesion: 0.06
Nodes (11): cosine_similarity(), get_vector_store(), InMemoryVectorStore, QdrantVectorStore, reset_vector_store(), SearchResult, VectorStore, memory_service() (+3 more)

### Community 5 - "MemoryService"
Cohesion: 0.08
Nodes (21): consolidate(), get_memory_service(), list_episodic(), list_procedural(), list_semantic(), search_memories(), store_procedural(), store_semantic() (+13 more)

### Community 6 - "sqlalchemy_ext_asyncio"
Cohesion: 0.18
Nodes (12): Base, Message, GraphEdge, GraphNode, EpisodicMemory, ProceduralMemory, SemanticMemory, VoiceRecording (+4 more)

### Community 7 - "SpeechService"
Cohesion: 0.07
Nodes (13): SpeechService, PersonasSettingsView, .body, .onDeviceSection, VoicePickerView, .body, .defaultVoices, .enhancedVoices (+5 more)

### Community 8 - "ChatMessage"
Cohesion: 0.10
Nodes (10): Settings, ChatMessage, ChatResult, LLMProvider, OllamaProvider, OpenRouterProvider, provider(), test_ollama_chat() (+2 more)

### Community 9 - ".processMessage()"
Cohesion: 0.15
Nodes (4): ChatService, ChatServiceE2ETests, ChatServiceCompactionTests, MockLLM

### Community 10 - "ConversationCompactorTests"
Cohesion: 0.11
Nodes (4): ConversationCompactor, StoredState, text, ConversationCompactorTests

### Community 11 - "SessionModel"
Cohesion: 0.09
Nodes (24): SessionModel, .modelLabel, .resolvedModel, .resolvedProvider, ArchivedSessionsView, .body, DashboardView, .allDreams (+16 more)

### Community 12 - "OnboardingView.swift"
Cohesion: 0.09
Nodes (31): AboutYouStep, .body, APIKeyStep, .body, BulletRow, BulletRow2, .body, .body (+23 more)

### Community 13 - "database.py"
Cohesion: 0.09
Nodes (13): get_agent_service(), list_agents(), route_message(), get_events(), get_safety_service(), get_summary(), get_progress(), get_therapy_service() (+5 more)

### Community 14 - "LocalModelService"
Cohesion: 0.13
Nodes (17): LocalModel, LocalModelService, .availableModels, .huggingFaceModels, .modelsDirectory, .downloadedLocalModels, .localAvailable, .resolvedLocalModel (+9 more)

### Community 15 - "schemas.py"
Cohesion: 0.11
Nodes (31): chat(), AgentResponse, AgentRouteResponse, ChatRequest, ChatResponse, GlobalDashboardResponse, GraphConnectionResponse, GraphEdgeCreate (+23 more)

### Community 16 - "AgentContext"
Cohesion: 0.14
Nodes (16): AdlerianAgent, .name, AgentContext, AgentOrchestrator, .agentNames, AgentResult, CrisisAgent, .name (+8 more)

### Community 17 - "dreams.py"
Cohesion: 0.14
Nodes (16): analyze_dream(), create_dream(), delete_dream(), extract_symbols(), get_dream(), get_dream_service(), json_loads(), list_dreams() (+8 more)

### Community 18 - "String"
Cohesion: 0.13
Nodes (16): GlobalMemoryModel, MemoryModel, MoodEntryModel, NarrativeDocument, SafetyEventModel, VoiceRecordingModel, GlobalMemoriesListView, .body (+8 more)

### Community 19 - "AutoBackupService"
Cohesion: 0.15
Nodes (9): AutoBackupConfig, AutoBackupService, .decoder, .encoder, .folderDisplayName, .isEnabled, .lastBackupDate, AvailableAutoBackup (+1 more)

### Community 20 - "ChatService"
Cohesion: 0.13
Nodes (12): get_chat_history(), create_session(), delete_session(), get_session(), list_sessions(), update_session(), get_chat_service(), SessionCreate (+4 more)

### Community 21 - "asyncio"
Cohesion: 0.14
Nodes (3): TestExtraction, TestGraphChatIntegration, TestGraphNodeOperations

### Community 22 - "SettingsView"
Cohesion: 0.09
Nodes (12): AboutYouSettingsView, .body, EncryptedBackupDocument, .readableContentTypes, PrivacySettingsView, .body, SettingsTabView, .body (+4 more)

### Community 23 - "GraphNodeModel"
Cohesion: 0.16
Nodes (6): GraphNodeModel, GraphService, EdgeSpec, Extraction, NodeSpec, GraphServiceTests

### Community 24 - "OpenRouterModel"
Cohesion: 0.11
Nodes (16): ModelPricing, ModelService, .freeModels, .paidModels, ModelsResponse, OpenRouterArchitecture, CodingKeys, inputModalities (+8 more)

### Community 25 - ".get()"
Cohesion: 0.10
Nodes (10): APIKeyProvider, .byokProviders, .cloudProvidersWithKeys, ProviderKeySection, .body, VoiceSettingsView, .body, .elevenLabsSection (+2 more)

### Community 26 - "SafetyServiceTests"
Cohesion: 0.13
Nodes (5): DreamService, CrisisResources, Resource, SafetyService, SafetyServiceTests

### Community 27 - "Session"
Cohesion: 0.19
Nodes (17): get_mode(), get_mode_service(), set_mode(), Session, ModeService, test_get_mode_default(), test_get_mode_not_found(), test_resolve_provider_auto() (+9 more)

### Community 28 - "DashboardView.swift"
Cohesion: 0.10
Nodes (19): Charts, NoteModel, .body, DashboardTabView, .body, .body, MoodCheckInCard, .body (+11 more)

### Community 29 - ".makeInMemoryContainer()"
Cohesion: 0.13
Nodes (3): MoodStore, InsightServiceTests, TestSupport

### Community 30 - "LocalLLMEngine"
Cohesion: 0.11
Nodes (9): LocalLLMEngine, LocalLLMError, busy, .errorDescription, loadFailed, notLoaded, timeout, LocalLLMEngineTests (+1 more)

### Community 31 - "Error"
Cohesion: 0.11
Nodes (6): ChatServiceStreamingTests, MockStreamingLLM, Error, keyDerivationFailed, malformed, sealFailed

### Community 32 - "ChatView"
Cohesion: 0.12
Nodes (6): ChatView, .body, .hasActiveCrisis, .isBusy, .modelLabel, .persona

### Community 33 - "GraphService"
Cohesion: 0.16
Nodes (16): create_edge(), create_node(), extract(), get_connections(), get_graph_service(), get_node(), get_patterns(), get_session_graph() (+8 more)

### Community 34 - "insights.py"
Cohesion: 0.18
Nodes (17): _build_summary(), get_adlerian_insights(), get_all_insights(), get_cycles(), get_dbt_recommendations(), get_insight_service(), get_shadow_observations(), refresh_insights() (+9 more)

### Community 35 - ".buildIncremental()"
Cohesion: 0.19
Nodes (4): MessageModel, NarrativeService, Source, NarrativeServiceTests

### Community 36 - "SwiftData"
Cohesion: 0.18
Nodes (3): Selfward, SwiftData, XCTest

### Community 37 - "notes.py"
Cohesion: 0.15
Nodes (10): create_note(), delete_note(), get_note_service(), list_notes(), update_note(), Note, NoteCreate, NoteResponse (+2 more)

### Community 38 - ".chat()"
Cohesion: 0.15
Nodes (5): GlobalMemory, SafetyEvent, GlobalMemoryService, _is_negated(), SafetyService

### Community 39 - "View"
Cohesion: 0.13
Nodes (12): AnimatedEmptyState, .body, BadgePill, .body, GradientHeader, .body, PersonaAvatar, RoundedCorner (+4 more)

### Community 40 - "SelfwardDesktop"
Cohesion: 0.14
Nodes (6): SelfwardDesktop, run(), run(), run(), create(), run()

### Community 41 - "graphify_pipeline.py"
Cohesion: 0.11
Nodes (8): test_delete_recording(), test_delete_recording_not_found(), test_list_recordings(), test_list_recordings_empty(), test_upload_audio(), test_upload_cleans_up_file(), test_voice_chat(), test_voice_chat_session_not_found()

### Community 42 - "String"
Cohesion: 0.16
Nodes (12): GraphEdgeModel, EdgesListView, .body, .filtered, FlowTagView, .body, NodeDetailView, .body (+4 more)

### Community 43 - "NarrativeView"
Cohesion: 0.12
Nodes (13): NarrativeSettingsSheet, .body, .cloudModelPlaceholder, .usesCloud, NarrativeView, .body, .document, .emptyDescription (+5 more)

### Community 44 - "SwiftUI"
Cohesion: 0.11
Nodes (13): AVFoundation, MarkdownText, .attributed, .body, CapturedBadgeRow, .body, CrisisBanner, .body (+5 more)

### Community 45 - "VoiceConversationController"
Cohesion: 0.19
Nodes (3): VoiceConversationController, .silenceInterval, VoiceUtterance

### Community 46 - "asyncio"
Cohesion: 0.17
Nodes (4): TestBuildContext, TestGenerateInsights, TestInsightsAPI, TestParseInsights

### Community 47 - "InsightCaptureServiceTests"
Cohesion: 0.18
Nodes (3): DreamCandidate, InsightCaptureService, InsightCaptureServiceTests

### Community 48 - "providers/__init__.py"
Cohesion: 0.19
Nodes (7): health_check(), HealthResponse, get_provider(), get_stt_provider(), STTProvider, TranscriptResult, MockSTTProvider

### Community 49 - "Codable"
Cohesion: 0.27
Nodes (14): AnthropicContentBlock, AnthropicMessage, AnthropicRequest, AnthropicResponse, AnthropicUsage, CrisisPattern, EmbeddingData, EmbeddingRequest (+6 more)

### Community 54 - ".add_node()"
Cohesion: 0.18
Nodes (3): TestGraphEdgeOperations, TestThemesAndPatterns, TestCycleDetection

### Community 55 - "SpiritualTradition"
Cohesion: 0.11
Nodes (14): SpiritualTradition, buddhist, christian, hindu, .id, interfaith, islamic, jewish (+6 more)

### Community 56 - ".body"
Cohesion: 0.16
Nodes (6): AppRootView, .body, RootTabView, SelfwardApp, .body, StoreProtection

### Community 57 - "api/voice.py"
Cohesion: 0.20
Nodes (6): delete_recording(), get_voice_service(), list_recordings(), upload_audio(), voice_chat(), VoiceService

### Community 59 - "KeychainService"
Cohesion: 0.28
Nodes (3): .passphrase, KeychainService, KeychainStoring

### Community 60 - "String"
Cohesion: 0.20
Nodes (5): HuggingFaceModelService, HFModel, HFSibling, .recommendedID, HuggingFaceCatalogTests

### Community 61 - "pytest"
Cohesion: 0.18
Nodes (9): test_chat_consolidates_memories(), test_chat_recalls_memories(), test_chat_session_not_found(), test_chat_with_history(), test_get_chat_history(), test_health_endpoint(), test_boundary_response_is_filtered(), test_crisis_resource_message_consistent() (+1 more)

### Community 62 - "test_dreams.py"
Cohesion: 0.21
Nodes (16): test_analyze_dream(), test_analyze_dream_not_found(), test_analyze_dream_provider_error(), test_create_dream(), test_delete_dream(), test_delete_dream_not_found(), test_dream_custom_date(), test_dream_date_default() (+8 more)

### Community 63 - "Theme"
Cohesion: 0.18
Nodes (6): .body, Theme, .narrativeBackground, .narrativeBackgroundDark, .chapterOrnament, .line

### Community 64 - "String"
Cohesion: 0.29
Nodes (3): LLMMessage, LLMService, LLMStreaming

### Community 66 - "LLMProvider"
Cohesion: 0.12
Nodes (16): LLMProvider, anthropic, .baseURL, deepseek, .displayName, .exampleModelID, groq, .id (+8 more)

### Community 67 - "PersonaKind"
Cohesion: 0.12
Nodes (13): PersonaKind, .avatarAssetName, .blurb, companion, .defaultName, .fallbackLabel, .icon, .id (+5 more)

### Community 71 - "TTSCoordinator"
Cohesion: 0.24
Nodes (4): TTSCoordinator, .isSpeaking, PrefetchedSentence, .provider

### Community 72 - "DreamModel"
Cohesion: 0.23
Nodes (8): DreamModel, DreamDetailView, .body, .feelings, .symbols, DreamsListView, .body, .sorted

### Community 73 - "Persona"
Cohesion: 0.25
Nodes (3): Persona, .displayName, TherapyService

### Community 74 - "Foundation"
Cohesion: 0.18
Nodes (4): BackupKit, Foundation, BadgeBackfillService, UserNotifications

### Community 75 - "LLMError"
Cohesion: 0.14
Nodes (11): BYOKLLMKit, LLMError, apiError, contextLengthExceeded, emptyResponse, .errorDescription, localModelLoadFailed, localModelNotDownloaded (+3 more)

### Community 77 - "base"
Cohesion: 0.14
Nodes (14): ASSETCATALOG_COMPILER_APPICON_NAME, BUNDLE_LOADER, CODE_SIGN_STYLE, CURRENT_PROJECT_VERSION, DEVELOPMENT_TEAM, ENABLE_PREVIEWS, GENERATE_INFOPLIST_FILE, INFOPLIST_FILE (+6 more)

### Community 78 - "NewSessionView"
Cohesion: 0.18
Nodes (9): ContentView, .body, SessionRow, .body, .personaKind, NewSessionView, .body, .defaultProviderLabel (+1 more)

### Community 80 - "test_notes.py"
Cohesion: 0.35
Nodes (11): test_create_journal_entry(), test_create_note_invalid_type(), test_create_session_note(), test_delete_note(), test_delete_note_not_found(), test_list_notes(), test_list_notes_empty_session(), test_note_types_defined() (+3 more)

### Community 81 - "env.py"
Cohesion: 0.17
Nodes (3): do_run_migrations(), run_migrations_online(), upgrade()

### Community 82 - "graph_ui.py"
Cohesion: 0.27
Nodes (5): get_graph_ui_service(), get_stats(), get_timeline(), get_visualization(), GraphUIService

### Community 84 - "DashboardService"
Cohesion: 0.33
Nodes (3): DashboardService, GlobalDashboard, SessionDashboard

### Community 87 - "test_insights.py"
Cohesion: 0.21
Nodes (6): cleanup_vector_store(), client(), db_session(), db_session(), graph_service(), insight_service()

### Community 88 - "CodingKeys"
Cohesion: 0.17
Nodes (11): CodingKeys, maxTokens, messages, model, system, CodingKeys, inputTokens, outputTokens (+3 more)

### Community 89 - "AppleFoundationEngine"
Cohesion: 0.23
Nodes (8): FoundationModels, AppleFoundationEngine, .isAvailable, .statusLabel, AppleFoundationError, .errorDescription, unavailable, appleFoundationModelAvailable()

### Community 91 - "AggregatedGraph"
Cohesion: 0.29
Nodes (4): AggregatedEdge, AggregatedGraph, AggregatedNode, GraphVisualizationSheetTests

### Community 92 - "LocalModelService.swift"
Cohesion: 0.17
Nodes (11): LocalModelKind, appleFoundation, gguf, LocalModelTemplate, chatML, gemma, llama3, phi3 (+3 more)

### Community 94 - "ModelPickerView"
Cohesion: 0.27
Nodes (4): ModelPickerView, .body, .freeSorted, .paidSorted

### Community 95 - "Selfward"
Cohesion: 0.18
Nodes (11): package, product, buildPhase, path, dependencies, deploymentTarget, platform, resources (+3 more)

### Community 97 - "CompanionPersonality"
Cohesion: 0.18
Nodes (11): CompanionPersonality, bold, calm, cheerful, deep, .id, .label, machiavelli (+3 more)

### Community 99 - "GraphVisualizationSheet"
Cohesion: 0.25
Nodes (4): GraphVisualizationSheet, .body, ShareSheet, WebKit

### Community 100 - "test_auth.py"
Cohesion: 0.33
Nodes (6): api_key(), test_auth_disabled_allows_request(), test_bearer_key_accepted(), test_missing_key_is_rejected(), test_wrong_key_rejected(), test_x_api_key_accepted()

### Community 101 - "DashboardService"
Cohesion: 0.27
Nodes (4): get_dashboard_service(), get_global_dashboard(), get_session_dashboard(), DashboardService

### Community 102 - "LLMSending"
Cohesion: 0.24
Nodes (3): ChatResult, LocalPromptOverflow, LLMSending

### Community 105 - "test_graph_ui.py"
Cohesion: 0.36
Nodes (8): test_stats_degree_distribution(), test_stats_empty(), test_stats_with_data(), test_timeline_empty(), test_timeline_with_data(), test_visualization_colors_and_shapes(), test_visualization_empty(), test_visualization_with_data()

### Community 106 - "test_safety.py"
Cohesion: 0.36
Nodes (8): test_boundary_detection(), test_crisis_detection_in_chat(), test_crisis_detection_multiple_patterns(), test_normal_chat_still_works_with_safety(), test_normal_message_no_crisis(), test_referral_logged(), test_safety_events_empty(), test_safety_summary()

### Community 107 - "CompanionGender"
Cohesion: 0.22
Nodes (8): CompanionGender, feminine, .id, .label, masculine, nonbinary, .promptLine, unspecified

### Community 109 - "qdrant"
Cohesion: 0.22
Nodes (8): image, ports, volumes, services, qdrant, version, volumes, qdrant_data

### Community 110 - "project.yml"
Cohesion: 0.22
Nodes (8): name, schemes, Selfward, test, settings, targets, gatherCoverageData, targets

### Community 111 - "SelfwardTests"
Cohesion: 0.22
Nodes (9): targets, target, build, dependencies, deploymentTarget, platform, settings, type (+1 more)

### Community 112 - "properties"
Cohesion: 0.22
Nodes (9): path, properties, NSMicrophoneUsageDescription, NSSpeechRecognitionUsageDescription, UILaunchScreen, UISupportedInterfaceOrientations, UISupportedInterfaceOrientations~ipad, info (+1 more)

### Community 114 - "EmbeddingService"
Cohesion: 0.28
Nodes (3): EmbeddingService, .isAvailable, NaturalLanguage

### Community 117 - "DashboardSheet"
Cohesion: 0.22
Nodes (9): DashboardSheet, dreams, edges, globalMemories, graphMap, .id, memories, nodes (+1 more)

### Community 118 - "test_dashboard.py"
Cohesion: 0.39
Nodes (7): test_global_dashboard_empty(), test_global_dashboard_recent_notes(), test_global_dashboard_tracks_graph_data(), test_global_dashboard_with_data(), test_session_dashboard_empty(), test_session_dashboard_summary_fields(), test_session_dashboard_with_data()

### Community 119 - "test_sessions.py"
Cohesion: 0.50
Nodes (6): test_create_session(), test_delete_session(), test_get_session(), test_get_session_not_found(), test_list_sessions(), test_update_session()

### Community 120 - "TherapyService"
Cohesion: 0.36
Nodes (4): TherapyService, db_session(), graph_service(), therapy_service()

### Community 123 - "TTSKeyProvider"
Cohesion: 0.25
Nodes (7): Combine, TTSKeyProvider, .displayName, elevenlabs, .keychainKey, .keyHint, VoiceLoopKit

### Community 125 - "Identifiable"
Cohesion: 0.38
Nodes (4): NodeConnectionsSheet, .body, Connection, .connections

### Community 126 - "packages"
Cohesion: 0.29
Nodes (7): exactVersion, url, from, url, packages, LLM, OnDeviceKit

### Community 128 - "options"
Cohesion: 0.33
Nodes (6): iOS, options, bundleIdPrefix, createIntermediateGroups, deploymentTarget, xcodeVersion

### Community 130 - "CodingKeys"
Cohesion: 0.33
Nodes (6): CodingKeys, architecture, contextLength, id, name, pricing

### Community 131 - "VoiceStatusBar"
Cohesion: 0.33
Nodes (5): VoiceStatusBar, .body, .icon, .label, .tint

### Community 133 - "AutoBackupError"
Cohesion: 0.40
Nodes (4): AutoBackupError, .errorDescription, noAutoBackupsFound, noFolderChosen

### Community 134 - "Phase"
Cohesion: 0.40
Nodes (5): Phase, idle, listening, speaking, thinking

### Community 137 - "sources"
Cohesion: 0.50
Nodes (4): sources, sources, excludes, path

## Knowledge Gaps
- **210 isolated node(s):** `PackageDescription`, `CryptoKit`, `CommonCrypto`, `sealFailed`, `malformed` (+205 more)
  These have ≤1 connection - possible missing edges. (Counts symbols only; 585 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **41 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `SessionModel` connect `SessionModel` to `.processMessage()`, `String`, `AutoBackupService`, `GraphNodeModel`, `SafetyServiceTests`, `DashboardView.swift`, `.makeInMemoryContainer()`, `Error`, `ChatView`, `.buildIncremental()`, `String`, `InsightCaptureServiceTests`, `InsightService`, `.recallRelevant()`, `PersonaKind`, `GraphExportServiceTests`, `.ephemeralDefaults()`, `DreamModel`, `Float`, `NewSessionView`, `DashboardService`, `.historyTokenBudget()`, `.restore()`, `ModelPickerView`, `GraphVisualizationSheet`, `NoteService`, `VoiceService`?**
  _High betweenness centrality (0.064) - this node is a cross-community bridge._
- **Are the 45 inferred relationships involving `SessionModel` (e.g. with `.buildIncremental()` and `.restore()`) actually correct?**
  _`SessionModel` has 45 INFERRED edges - model-reasoned connections that need verification._
- **What connects `PackageDescription`, `CryptoKit`, `CommonCrypto` to the rest of the system?**
  _210 weakly-connected nodes found - possible missing edges._
- **Should `cytoscape.min.js` be split into smaller, more focused modules?**
  _Cohesion score 0.05041797283176593 - nodes in this community are weakly interconnected._
- **Why does `Foundation` connect `Foundation` to `PINService`, `BackupRestorePlan`, `AgentContext`, `String`, `AutoBackupService`, `GraphNodeModel`, `OpenRouterModel`, `SafetyServiceTests`, `LocalLLMEngine`, `.buildIncremental()`, `SwiftData`, `SwiftUI`, `InsightCaptureServiceTests`, `Codable`, `InsightService`, `KeychainService`, `String`, `.recallRelevant()`, `PersonaKind`, `Persona`, `LLMError`, `Float`, `DashboardService`, `AppleFoundationEngine`, `AggregatedGraph`, `LocalModelService.swift`, `EmbeddingService`, `NoteService`, `TTSKeyProvider`?**
  _High betweenness centrality (0.046) - this node is a cross-community bridge._
- **Are the 31 inferred relationships involving `ChatService` (e.g. with `AgentOrchestrator` and `.testAssistantBubbleIsBadgedWithCapturedInsights()`) actually correct?**
  _`ChatService` has 31 INFERRED edges - model-reasoned connections that need verification._
- **Should `PINService` be split into smaller, more focused modules?**
  _Cohesion score 0.052125100240577385 - nodes in this community are weakly interconnected._