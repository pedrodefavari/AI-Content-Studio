# Graph Report - AI-Content-Studio  (2026-12-15)

## Corpus Check
- 93 files · ~61,569 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 12 file(s) not represented in the graph (top: (none) 6, .example 1, .onnx 1)

## Summary
- 1063 nodes · 2597 edges · 67 communities (50 shown, 17 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 158 edges (avg confidence: 0.88)
- Token cost: 0 input · 104,401 output

## Community Hubs (Navigation)
- Agent Director & Storyboard
- Backend App & Workers
- Frontend Dependencies
- SQLite Job Queue
- Docker Compose Deploy
- Shorts Pipeline & Captions
- Config & Secrets
- Style Engine
- Multi-Model Gateway
- Brand & Director Pages
- Timeline Editor Engine
- Google Gemini Client
- Database & Social Publish
- VideoFX Automation
- Frontend Page Types
- Settings & Studio UI
- Director API
- CI Workflow
- Clip Analysis
- Legacy Agent System
- Audio Mixing & Downloads
- Campaigns API
- TS Config
- Main Pipeline & B-Roll
- Studio Chat API
- Sentence Snapping
- Generation API
- Urdu TTS Pipeline Utils
- Scheduler & Job Submit
- Clipper API
- Production Readiness Tests
- Release Security Tests
- App Shell & Layout
- Clip Intelligence Scoring
- README Features
- Explainer Engine
- License Manager
- MCP Plugin Registry
- Writer Agent & News
- WaveSpeed Client
- Deployment Docs
- Magic Clipper Docs
- FFmpeg Tests
- History Page
- Publish Page
- Publish API
- Clipper Page
- WebSocket Manager
- Campaign Manager
- Install Docs
- Frontend Docs
- Clip Dedup (NMS)
- Campaigns Page
- Dashboard Page
- Release Checks
- Validation Docs
- MCP Permissions
- Job Recovery
- Transcript Windows
- Word Remap
- Dashboard Stats
- Next.js Agent Rules
- PostCSS Config

## God Nodes (most connected - your core abstractions)
1. `apiFetch()` - 53 edges
2. `load_config()` - 47 edges
3. `GoogleClient` - 42 edges
4. `update_job()` - 33 edges
5. `analyze_video()` - 32 edges
6. `create_job()` - 30 edges
7. `AutonomousStudioOrchestrator` - 28 edges
8. `WaveSpeedClient` - 24 edges
9. `submit_to_queue()` - 22 edges
10. `get_job()` - 22 edges

## Surprising Connections (you probably didn't know these)
- `Self-Healing QA Retry Loop` --references--> `QualityAssuranceAgent`  [INFERRED]
  README.md → server/core/agent_system.py
- `ExplainerEngine` --uses--> `GoogleClient`  [INFERRED]
  server/core/explainer_engine.py → api_clients.py
- `AutonomousStudioOrchestrator` --uses--> `GoogleClient`  [INFERRED]
  server/core/orchestrator.py → api_clients.py
- `ExplainerEngine` --uses--> `WaveSpeedClient`  [INFERRED]
  server/core/explainer_engine.py → api_clients.py
- `AutonomousStudioOrchestrator` --uses--> `WaveSpeedClient`  [INFERRED]
  server/core/orchestrator.py → api_clients.py

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Supervisory Agent Team** — readme_agent_director, server_core_agent_system_strategyagent, server_core_agent_system_trenddiscoveryagent, server_core_agent_system_researchagent, server_core_agent_system_creativedirectoragent, server_core_agent_system_qualityassuranceagent, server_core_agent_system_learningagent [EXTRACTED 1.00]
- **Multimodal Viral Clip Detection** — readme_magic_clipper, readme_multimodal_hotspot_fusion, readme_whisper, readme_opencv, readme_speaker_tracking [EXTRACTED 1.00]
- **Authenticated Compose Deployment** — deployment_docker_compose, deployment_https_reverse_proxy, deployment_studio_api_token, deployment_secure_cookies, deployment_studio_public_origin [EXTRACTED 1.00]

## Communities (67 total, 17 thin omitted)

### Community 0 - "Agent Director & Storyboard"
Cohesion: 0.07
Nodes (30): get_multimodal_boost(), Autonomous AI Agent Director & Visual Storyboard, Scene Locking & Selective Regeneration, BaseModularAgent, CreativeDirectorAgent, LearningAgent, QACheckResult, QualityAssuranceAgent (+22 more)

### Community 1 - "Backend App & Workers"
Cohesion: 0.06
Nodes (22): shutdown_workers(), start_workers(), start_scheduler(), stop_scheduler(), authenticated(), copy_upload(), is_auth_enabled(), RequestSizeLimit (+14 more)

### Community 2 - "Frontend Dependencies"
Cohesion: 0.08
Nodes (32): eslint, eslint-config-next, react-dom, tailwindcss, @tailwindcss/postcss, @types/node, @types/react, @types/react-dom (+24 more)

### Community 3 - "SQLite Job Queue"
Cohesion: 0.15
Nodes (22): Job, JobLog, QueueTask, add_log(), _decode_argument(), _encode_argument(), get_job(), get_job_stages() (+14 more)

### Community 4 - "Docker Compose Deploy"
Cohesion: 0.06
Nodes (32): build, condition, environment, healthcheck, init, restart, volumes, backend (+24 more)

### Community 5 - "Shorts Pipeline & Captions"
Cohesion: 0.11
Nodes (16): generate_captions(), _ass_color_tag(), _ass_escape(), build_clip_ass(), compute_visual_motion_profile(), fetch_b_roll_video(), _has_audio(), _load_job_words() (+8 more)

### Community 6 - "Config & Secrets"
Cohesion: 0.14
Nodes (10): is_masked_value(), load_config(), mask_secret(), save_config(), update_config(), delete_asset(), upload_asset(), update_app_settings() (+2 more)

### Community 7 - "Style Engine"
Cohesion: 0.14
Nodes (15): EditingStyleProfile, analyze_reference_video(), AudioStyle, CaptionStyle, delete_style_profile(), EditingRules, get_all_style_profiles(), save_style_profile() (+7 more)

### Community 8 - "Multi-Model Gateway"
Cohesion: 0.10
Nodes (7): BaseModelProvider, GeminiProvider, ModelGateway, OllamaProvider, OpenAICompatibleProvider, mock_gateway(), MockProvider

### Community 9 - "Brand & Director Pages"
Cohesion: 0.13
Nodes (25): BrandStudioPage(), fetchStyles(), handleAnalyzeReference(), handleDeleteStyle(), handleSaveBrandKit(), handleSaveEditedStyle(), handleSelectStyle(), handleUploadBrandAsset() (+17 more)

### Community 10 - "Timeline Editor Engine"
Cohesion: 0.16
Nodes (12): create_default_multitrack_timeline(), edit_transcript_text(), process_conversational_ai_edit(), ProjectTimeline, TimelineClip, TimelineTrack, AICommandRequest, create_timeline() (+4 more)

### Community 11 - "Google Gemini Client"
Cohesion: 0.17
Nodes (3): get_style_profile(), GoogleClient, handle_api_errors()

### Community 12 - "Database & Social Publish"
Cohesion: 0.16
Nodes (12): AnalyticsSnapshot, ContentCampaign, get_db(), JobStage, OAuthState, OAuthToken, export_manual_bundle(), get_social_status() (+4 more)

### Community 13 - "VideoFX Automation"
Cohesion: 0.11
Nodes (7): VideoFXClient, run_videofx_task(), start_login(), start_videofx(), stop_videofx_job(), videofx_websocket_endpoint(), VideoFXRequest

### Community 14 - "Frontend Page Types"
Cohesion: 0.18
Nodes (15): lucide-react, react, AudioStyle, CaptionStyle, EditingRules, StyleProfile, Campaign, GeneratedClip (+7 more)

### Community 15 - "Settings & Studio UI"
Cohesion: 0.16
Nodes (15): SettingsPage(), CreatorStudio(), CreatorStudioForm(), handleCancel(), handleGenerate(), PIPELINE_STEPS, TabSelect(), TabSelectProps (+7 more)

### Community 16 - "Director API"
Cohesion: 0.18
Nodes (14): AutonomousPlanRequest, DirectorRequest, regenerate_scene_endpoint(), RegenerateSceneRequest, render_approved_plan(), RenderPlanRequest, run_autonomous_orchestrator_task(), run_director_task() (+6 more)

### Community 17 - "CI Workflow"
Cohesion: 0.12
Nodes (19): runs-on, steps, run, defaults, runs-on, steps, jobs, backend (+11 more)

### Community 18 - "Clip Analysis"
Cohesion: 0.14
Nodes (14): analyze_video(), compute_audio_energy_peaks(), extract_clip_transcript_segments(), _llm_json(), build_candidate_prompt(), build_rerank_prompt(), _clamp_int(), composite_score() (+6 more)

### Community 19 - "Legacy Agent System"
Cohesion: 0.24
Nodes (8): AgentOrchestrator, BaseAgent, DirectorAgent, EditorAgent, ImageGenAgent, generate_image(), VideoGenAgent, generate_video()

### Community 20 - "Audio Mixing & Downloads"
Cohesion: 0.16
Nodes (5): mix_audio_with_music(), normalize_audio_loudness(), run_director_pipeline(), download_youtube_video(), _find_cookie_file()

### Community 21 - "Campaigns API"
Cohesion: 0.14
Nodes (9): CampaignCreate, create_campaign(), delete_campaign(), get_campaigns(), toggle_campaign(), ExplainerRequest, run_explainer_task(), on_progress() (+1 more)

### Community 22 - "TS Config"
Cohesion: 0.11
Nodes (18): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+10 more)

### Community 24 - "Studio Chat API"
Cohesion: 0.24
Nodes (11): ChatMessage, ChatRequest, DummyUI, generate_script(), generate_storyboard(), handle_chat(), render_video(), RenderRequest (+3 more)

### Community 25 - "Sentence Snapping"
Cohesion: 0.15
Nodes (10): build_sentences(), kept_intervals_from_segments(), snap_to_boundaries(), test_composite_score_penalises_context_dependency_and_dead_air(), test_deleted_segments_become_ripple_cuts(), test_multimodal_score_is_relative_to_video_baseline(), test_sentences_split_on_punctuation_and_pauses(), test_snap_aligns_to_sentence_edges_and_enforces_duration() (+2 more)

### Community 26 - "Generation API"
Cohesion: 0.15
Nodes (9): TrendAgent, cancel_job(), delete_project(), get_app_settings(), get_job_status(), get_viral_topics(), JobUI, serve_media_file() (+1 more)

### Community 27 - "Urdu TTS Pipeline Utils"
Cohesion: 0.14
Nodes (6): format_timestamp(), get_whisper_model(), normalize_urdu_and_roman_urdu(), sanitize_ffmpeg_path(), sanitize_for_tts(), test_urdu_and_roman_urdu_normalization()

### Community 28 - "Scheduler & Job Submit"
Cohesion: 0.23
Nodes (11): create_job(), submit_to_queue(), DummyUI, scheduler_loop(), GenerationRequest, run_pipeline_task(), update_progress(), start_quick_generation() (+3 more)

### Community 29 - "Clipper API"
Cohesion: 0.26
Nodes (11): ClipperRequest, _fail(), _make_callback(), update_callback(), RenderRequest, run_analyze_local_task(), run_analyze_task(), run_render_task() (+3 more)

### Community 30 - "Production Readiness Tests"
Cohesion: 0.14
Nodes (5): test_dashboard_stats_endpoint(), test_publish_and_social_path_traversal_blocked(), test_style_routes_both_singular_and_plural(), test_tools_media_workspace_resolution(), test_wavespeed_key_synchronization()

### Community 31 - "Release Security Tests"
Cohesion: 0.21
Nodes (5): test_conversion_ignores_client_filename(), test_oauth_requires_state_and_consumes_it_once(), test_second_backend_worker_cannot_start(), test_upload_limit_removes_partial_file(), test_websocket_requires_auth_and_origin()

### Community 32 - "App Shell & Layout"
Cohesion: 0.19
Nodes (7): next, nextConfig, metadata, RootLayout(), Sidebar(), ConfigProvider(), saveConfig()

### Community 33 - "Clip Intelligence Scoring"
Cohesion: 0.26
Nodes (7): annotate_lines(), flush(), diversify(), multimodal_score(), _profile_slice_mean(), _zscore_fn(), test_diversify_limits_single_category_domination()

### Community 34 - "README Features"
Cohesion: 0.15
Nodes (12): AI Content Studio Next-Gen v2.0, Broadcast Loudness Normalization (EBU R128), Auto-Pilot Campaigns, Live Brand Kit Studio, Dynamic Karaoke Captions, Faceless Explainer Videos, Smart Media Utilities (Auto-Captioner, Aspect Converter, TTS), start.bat 1-Click Launcher (+4 more)

### Community 36 - "License Manager"
Cohesion: 0.22
Nodes (5): delete_license(), get_license(), is_activated(), save_license(), validate_key()

### Community 37 - "MCP Plugin Registry"
Cohesion: 0.29
Nodes (3): MCPPluginRegistry, MCPToolDefinition, MCPToolExecutionResult

### Community 41 - "Deployment Docs"
Cohesion: 0.24
Nodes (10): Deployment Guide, data/ Private Data Directory, Data Migration (migrate_data.py), Docker Compose Deployment, HTTPS Reverse Proxy, Local Development Setup, STUDIO_SECURE_COOKIES, STUDIO_API_TOKEN (+2 more)

### Community 42 - "Magic Clipper Docs"
Cohesion: 0.24
Nodes (8): B-Roll Auto-Injection, FastAPI Backend (Python 3.12, Uvicorn), Magic AI Clipper 2.0, Multi-Model Router (Gemini, OpenAI-compatible, Ollama), OpenCV, pysubs2, OpenAI Whisper Transcription, yt-dlp

### Community 43 - "FFmpeg Tests"
Cohesion: 0.31
Nodes (4): is_ffmpeg_available(), synthetic_video(), test_ffmpeg_audio_ducking_filtergraph(), test_ffmpeg_synthetic_generation_and_crop()

### Community 44 - "History Page"
Cohesion: 0.27
Nodes (8): HistoryPage(), fetchHistory(), handleDelete(), retryJob(), Job, loadHistory(), Project, ProjectVideo

### Community 45 - "Publish Page"
Cohesion: 0.24
Nodes (8): InstagramIcon(), PlatformStatus, PublishingProject, PublishPage(), handleConnectYouTube(), handleExportBundle(), handlePublish(), YoutubeIcon()

### Community 46 - "Publish API"
Cohesion: 0.31
Nodes (5): media_path(), get_publishing_library(), publish_to_youtube(), PublishRequest, validate_media_path()

### Community 47 - "Clipper Page"
Cohesion: 0.22
Nodes (6): ClipperPage(), handleGenerate(), handlePublish(), handleRenderSelected(), TimelineEditor(), handleApplyAICommand()

### Community 50 - "Install Docs"
Cohesion: 0.29
Nodes (7): Complete Installation Guide, Google Gemini API Key Setup, Backend Setup (FastAPI & AI Pipeline), FFmpeg, python-multipart, Running the Studio (backend 8008, frontend 3000), System Requirements (Python 3.10+, Node 18+, FFmpeg)

### Community 51 - "Frontend Docs"
Cohesion: 0.33
Nodes (6): Frontend Setup (Next.js Dashboard), Next.js Frontend with WebSockets, Tech Stack & Architecture, Next.js Web README, next/font Geist, Deploy on Vercel

### Community 52 - "Clip Dedup (NMS)"
Cohesion: 0.33
Nodes (4): _heuristic_candidates(), non_max_suppression(), temporal_iou(), test_nms_removes_overlapping_duplicates()

### Community 53 - "Campaigns Page"
Cohesion: 0.60
Nodes (6): CampaignsPage(), fetchCampaigns(), handleCreate(), handleDelete(), handleToggle(), loadCampaigns()

### Community 54 - "Dashboard Page"
Cohesion: 0.53
Nodes (5): Dashboard(), getGreeting(), RecentProject, subscribeToClock(), getMediaUrl()

### Community 55 - "Release Checks"
Cohesion: 0.40
Nodes (4): Release Checks (CI), GitHub Actions, requirements.lock, Test Suite (38 passing)

### Community 56 - "Validation Docs"
Cohesion: 0.40
Nodes (3): Validation Report, HTTP Smoke Test, VideoFX

## Knowledge Gaps
- **23 isolated node(s):** `data/ Private Data Directory`, `HTTPS Reverse Proxy`, `STUDIO_SECURE_COOKIES`, `POST /api/jobs/{job_id}/retry`, `GitHub Actions` (+18 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 335 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **17 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Next.js Web README` connect `Frontend Docs` to `Dashboard Page`?**
  _High betweenness centrality (0.234) - this node is a cross-community bridge._
- **Are the 6 inferred relationships involving `GoogleClient` (e.g. with `DirectorAgent` and `TrendAgent`) actually correct?**
  _`GoogleClient` has 6 INFERRED edges - model-reasoned connections that need verification._
- **What connects `data/ Private Data Directory`, `HTTPS Reverse Proxy`, `STUDIO_SECURE_COOKIES` to the rest of the system?**
  _23 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Agent Director & Storyboard` be split into smaller, more focused modules?**
  _Cohesion score 0.07108478341355054 - nodes in this community are weakly interconnected._
- **Why does `AI Content Studio Next-Gen v2.0` connect `README Features` to `Agent Director & Storyboard`, `Backend App & Workers`, `Deployment Docs`, `Magic Clipper Docs`, `Frontend Docs`, `Release Checks`, `Job Recovery`?**
  _High betweenness centrality (0.184) - this node is a cross-community bridge._
- **Should `Backend App & Workers` be split into smaller, more focused modules?**
  _Cohesion score 0.0636734693877551 - nodes in this community are weakly interconnected._
- **Why does `Tech Stack & Architecture` connect `Frontend Docs` to `README Features`, `Magic Clipper Docs`?**
  _High betweenness centrality (0.143) - this node is a cross-community bridge._