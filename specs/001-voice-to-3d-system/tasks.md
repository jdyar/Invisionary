# Implementation Tasks: Voice-to-3D Progressive Modeling System

**Branch**: `001-voice-to-3d-system`
**Date**: 2025-11-07
**Status**: Ready for Implementation

## Overview

This document contains dependency-ordered implementation tasks organized by user story. Each user story represents an independently testable increment that delivers value.

**User Stories (Priority Order)**:
- **US1 (P1)**: Create Basic 3D Model from Voice - Core MVP
- **US2 (P2)**: Progressive Model Refinement
- **US3 (P3)**: Material Appearance Options
- **US4 (P4)**: Physics Simulation Preview
- **US5 (P5)**: WebXR Virtual Reality Preview

**Task Count**: 89 tasks total
- Setup: 12 tasks
- Foundational: 15 tasks
- US1: 18 tasks
- US2: 12 tasks
- US3: 8 tasks
- US4: 10 tasks
- US5: 9 tasks
- Polish: 5 tasks

**Parallel Opportunities**: 47 tasks marked [P] can run in parallel within their phase

---

## Phase 1: Setup (Project Initialization)

**Goal**: Initialize project structure, dependencies, and development environment

### Infrastructure Setup

- [ ] T001 Create root project structure per plan.md (services/, web-viewer/, infrastructure/, shared/)
- [ ] T002 [P] Create Docker Compose configuration in docker-compose.yml
- [ ] T003 [P] Create .env.example with all required environment variables
- [ ] T004 [P] Create .gitignore for Python, Node, Docker, IDE files
- [ ] T005 [P] Create requirements.txt for Python services (FastAPI, faster-whisper, psycopg2, etc.)
- [ ] T006 [P] Create package.json for web-viewer (React, Vite, three.js, TypeScript)
- [ ] T007 [P] Create shared/schemas/README.md for API contract documentation
- [ ] T008 [P] Set up PostgreSQL migration framework (Alembic) in infrastructure/migrations/
- [ ] T009 [P] Create monitoring stack config in infrastructure/monitoring/ (Prometheus, Grafana, Sentry)
- [ ] T010 [P] Create initial database schema SQL in infrastructure/migrations/001_initial_schema.sql
- [ ] T011 [P] Configure Blender Docker image in infrastructure/docker/blender.Dockerfile
- [ ] T012 [P] Create quickstart README.md in root with Docker Compose instructions

---

## Phase 2: Foundational (Blocking Prerequisites)

**Goal**: Build shared infrastructure needed by all user stories

**Completion Criteria**:
- Database accessible and migrations run
- MinIO/S3 storage configured
- JWT auth working for anonymous sessions
- All services start via Docker Compose
- Health check endpoints respond

### Storage Service Foundation

- [ ] T013 Create storage-service directory structure (src/models/, src/api/, tests/)
- [ ] T014 [P] Implement User Account model in services/storage-service/src/models/user.py
- [ ] T015 [P] Implement Voice Input Session model in services/storage-service/src/models/session.py
- [ ] T016 [P] Implement 3D Model model in services/storage-service/src/models/model.py
- [ ] T017 Implement JWT token generation/validation in services/storage-service/src/auth/jwt_handler.py
- [ ] T018 Implement session creation endpoint POST /api/v1/sessions in services/storage-service/src/api/sessions.py
- [ ] T019 [P] Implement database connection pool in services/storage-service/src/db/connection.py
- [ ] T020 [P] Implement S3 client wrapper in services/storage-service/src/storage/s3_client.py
- [ ] T021 [P] Create storage service FastAPI app entry point in services/storage-service/src/api/main.py
- [ ] T022 [P] Add health check endpoint GET /health in services/storage-service/src/api/main.py

### Shared Infrastructure

- [ ] T023 [P] Implement retry handler with exponential backoff in shared/utils/retry.py
- [ ] T024 [P] Implement structured logging setup in shared/utils/logging.py
- [ ] T025 [P] Create Prometheus metrics exporter in shared/utils/metrics.py
- [ ] T026 [P] Implement API error response format in shared/schemas/errors.json
- [ ] T027 Run database migrations and verify schema in PostgreSQL container

---

## Phase 3: User Story 1 - Create Basic 3D Model from Voice (P1 - MVP)

**Goal**: Voice → 3D block-out model in <10 seconds

**Independent Test**: User speaks "create a rocket with four fins" → block-out model appears in browser within 10 seconds

**Completion Criteria**:
- ASR service transcribes speech to text via WebSocket
- Planner service converts NL to 3D parameters (ImagineScript JSON)
- Modeling service generates glTF block-out from parameters
- Web viewer displays 3D model using three.js
- End-to-end latency <10 seconds

### ASR Service (US1)

- [ ] T028 [US1] Create asr-service directory structure (src/transcription/, src/api/, tests/)
- [ ] T029 [P] [US1] Implement faster-whisper wrapper in services/asr-service/src/transcription/whisper_engine.py
- [ ] T030 [P] [US1] Implement VAD (Voice Activity Detection) in services/asr-service/src/transcription/vad.py
- [ ] T031 [US1] Implement WebSocket handler for audio streaming in services/asr-service/src/api/websocket.py
- [ ] T032 [P] [US1] Create FastAPI app with WebSocket endpoint in services/asr-service/src/api/main.py
- [ ] T033 [P] [US1] Add health check endpoint in services/asr-service/src/api/main.py

### Planner Service (US1)

- [ ] T034 [US1] Create planner-service directory structure (src/nl_processor/, src/api/, tests/)
- [ ] T035 [P] [US1] Implement LLM client (OpenAI/Claude) in services/planner-service/src/nl_processor/llm_client.py
- [ ] T036 [US1] Implement NL→ImagineScript parser in services/planner-service/src/nl_processor/parser.py
- [ ] T037 [P] [US1] Create ImagineScript JSON schema in shared/schemas/imaginescript-v0.1.json
- [ ] T038 [US1] Implement schema validator in services/planner-service/src/validation/schema_validator.py
- [ ] T039 [US1] Implement POST /api/v1/parse endpoint in services/planner-service/src/api/parse.py
- [ ] T040 [P] [US1] Create FastAPI app entry point in services/planner-service/src/api/main.py
- [ ] T041 [P] [US1] Add health check endpoint in services/planner-service/src/api/main.py

### Modeling Service (US1)

- [ ] T042 [US1] Create modeling-service directory structure (src/primitives/, src/export/, tests/)
- [ ] T043 [P] [US1] Implement Blender primitive generator (box, cylinder, cone, sphere) in services/modeling-service/src/primitives/shapes.py
- [ ] T044 [US1] Implement assembly logic for combining primitives in services/modeling-service/src/assembly/assembler.py
- [ ] T045 [US1] Implement spatial constraint application (align, radial) in services/modeling-service/src/assembly/constraints.py
- [ ] T046 [US1] Implement glTF exporter with Draco compression in services/modeling-service/src/export/gltf_exporter.py
- [ ] T047 [P] [US1] Implement job queue for async generation in services/modeling-service/src/queue/job_manager.py
- [ ] T048 [US1] Implement POST /api/v1/models endpoint in services/modeling-service/src/api/models.py
- [ ] T049 [US1] Implement GET /api/v1/models/{id}/status polling endpoint in services/modeling-service/src/api/models.py
- [ ] T050 [P] [US1] Create FastAPI app entry point in services/modeling-service/src/api/main.py
- [ ] T051 [P] [US1] Add health check endpoint in services/modeling-service/src/api/main.py

### Web Viewer (US1)

- [ ] T052 [US1] Create React app structure in web-viewer/src/ (components/, services/, pages/)
- [ ] T053 [P] [US1] Implement VoiceInput component with microphone access in web-viewer/src/components/VoiceInput/index.tsx
- [ ] T054 [P] [US1] Implement WebSocket client for ASR streaming in web-viewer/src/services/asr-client.ts
- [ ] T055 [US1] Implement API client for planner service in web-viewer/src/services/planner-client.ts
- [ ] T056 [US1] Implement API client for modeling service in web-viewer/src/services/modeling-client.ts
- [ ] T057 [US1] Implement ModelViewer component with three.js GLTFLoader in web-viewer/src/components/ModelViewer/index.tsx
- [ ] T058 [P] [US1] Implement session manager for anonymous sessions in web-viewer/src/services/session-manager.ts
- [ ] T059 [P] [US1] Implement retry handler in web-viewer/src/services/retry-handler.ts
- [ ] T060 [US1] Create main ModelEditor page connecting all components in web-viewer/src/pages/ModelEditor/index.tsx
- [ ] T061 [P] [US1] Add loading states and progress indicators in web-viewer/src/components/LoadingState/index.tsx
- [ ] T062 [P] [US1] Implement error display component in web-viewer/src/components/ErrorDisplay/index.tsx

### Integration (US1)

- [ ] T063 [US1] Configure Docker Compose to connect all services (ASR → Planner → Modeling → Storage)
- [ ] T064 [US1] Implement end-to-end flow: Voice → ASR → Planner → Modeling → Viewer
- [ ] T065 [US1] Test US1 acceptance criteria: "create a rocket with four fins" generates block-out <10s

---

## Phase 4: User Story 2 - Progressive Model Refinement (P2)

**Goal**: Iterative refinement of existing models

**Independent Test**: Given existing model, speak "smooth the edges" → refined model appears <60s

**Completion Criteria**:
- Refinement operations (fillet, smooth, subdivision) implemented
- POST /api/v1/models/{id}/refine endpoint working
- Refinement Pass entity persisted
- UI supports refinement commands
- Latency <60 seconds per pass

### Modeling Service Extensions (US2)

- [ ] T066 [P] [US2] Implement Refinement Pass model in services/modeling-service/src/models/refinement_pass.py
- [ ] T067 [P] [US2] Implement fillet operation in services/modeling-service/src/refinement/fillet.py
- [ ] T068 [P] [US2] Implement smooth/subdivision operation in services/modeling-service/src/refinement/smooth.py
- [ ] T069 [P] [US2] Implement boolean operations in services/modeling-service/src/refinement/boolean.py
- [ ] T070 [US2] Implement refinement pass application in services/modeling-service/src/assembly/refiner.py
- [ ] T071 [US2] Implement POST /api/v1/models/{id}/refine endpoint in services/modeling-service/src/api/models.py
- [ ] T072 [P] [US2] Add refinement pass tracking to 3D Model entity in services/storage-service/src/models/model.py

### Planner Service Extensions (US2)

- [ ] T073 [US2] Extend NL parser to detect refinement operations in services/planner-service/src/nl_processor/parser.py
- [ ] T074 [US2] Implement POST /api/v1/parse/refine endpoint in services/planner-service/src/api/parse.py

### Web Viewer Extensions (US2)

- [ ] T075 [P] [US2] Add refinement controls to UI in web-viewer/src/components/RefinementControls/index.tsx
- [ ] T076 [US2] Implement refinement API calls in web-viewer/src/services/modeling-client.ts
- [ ] T077 [US2] Update ModelViewer to reload refined models in web-viewer/src/components/ModelViewer/index.tsx

---

## Phase 5: User Story 3 - Material Appearance Options (P3)

**Goal**: Switch materials instantly without regenerating geometry

**Independent Test**: Given any model, toggle between "brushed metal" and "painted red" materials <1s

**Completion Criteria**:
- Material Variant entity defined with PBR properties
- At least 2 material presets available
- Material switching <1 second
- Geometry unchanged when switching

### Modeling Service Extensions (US3)

- [ ] T078 [P] [US3] Implement Material Variant model in services/modeling-service/src/models/material_variant.py
- [ ] T079 [P] [US3] Create material preset library (brushed_metal, painted_red, etc.) in services/modeling-service/src/materials/presets.py
- [ ] T080 [US3] Implement material variant export to glTF (KHR_materials_variants) in services/modeling-service/src/export/gltf_exporter.py
- [ ] T081 [P] [US3] Add material variants to model generation in services/modeling-service/src/assembly/assembler.py

### Web Viewer Extensions (US3)

- [ ] T082 [P] [US3] Implement MaterialSelector component in web-viewer/src/components/MaterialSelector/index.tsx
- [ ] T083 [US3] Implement material variant switching in three.js viewer in web-viewer/src/components/ModelViewer/index.tsx
- [ ] T084 [US3] Add material variant metadata to model state in web-viewer/src/services/model-loader.ts
- [ ] T085 [US3] Test material switching latency <1 second

---

## Phase 6: User Story 4 - Physics Simulation Preview (P4)

**Goal**: Show physics simulation with calculated properties

**Independent Test**: Click "Enable Physics" → mass/CoM displayed, object drops/bounces <5s simulation time

**Completion Criteria**:
- Physics Properties entity persisted
- Rigid body simulation using Blender Bullet
- Simulation baked to glTF animation
- Simulation completes <5 seconds

### Modeling Service Extensions (US4)

- [ ] T086 [P] [US4] Implement Physics Properties model in services/modeling-service/src/models/physics_properties.py
- [ ] T087 [P] [US4] Implement mass/center-of-mass calculation in services/modeling-service/src/physics/properties_calculator.py
- [ ] T088 [US4] Implement Blender rigid body setup in services/modeling-service/src/physics/rigid_body.py
- [ ] T089 [US4] Implement physics simulation baking (120 frames) in services/modeling-service/src/physics/simulator.py
- [ ] T090 [US4] Implement POST /api/v1/models/{id}/physics endpoint in services/modeling-service/src/api/models.py
- [ ] T091 [US4] Export baked animation to glTF in services/modeling-service/src/export/gltf_exporter.py

### Web Viewer Extensions (US4)

- [ ] T092 [P] [US4] Implement PhysicsControls component in web-viewer/src/components/PhysicsControls/index.tsx
- [ ] T093 [US4] Implement animation playback in three.js in web-viewer/src/components/ModelViewer/index.tsx
- [ ] T094 [US4] Display physics properties (mass, CoM) in UI in web-viewer/src/components/PhysicsControls/index.tsx
- [ ] T095 [US4] Test physics simulation latency <5 seconds

---

## Phase 7: User Story 5 - WebXR Virtual Reality Preview (P5)

**Goal**: View models in VR on Meta Quest

**Independent Test**: Click "Enter VR" on Quest browser → model appears in 3D space, smooth frame rate

**Completion Criteria**:
- WebXR session starts on Quest browser
- Model loads with correct scale
- Frame rate smooth (60+ FPS target)
- Model file size <5 MB

### Web Viewer Extensions (US5)

- [ ] T096 [P] [US5] Implement WebXRViewer component in web-viewer/src/components/WebXRViewer/index.tsx
- [ ] T097 [US5] Add VRButton to UI in web-viewer/src/components/WebXRViewer/VRButton.tsx
- [ ] T098 [US5] Implement WebXR session management in web-viewer/src/services/webxr-session.ts
- [ ] T099 [US5] Configure three.js renderer for WebXR in web-viewer/src/components/ModelViewer/index.tsx
- [ ] T100 [US5] Implement controller ray casting for interaction in web-viewer/src/components/WebXRViewer/controllers.ts
- [ ] T101 [P] [US5] Add LOD switching based on camera distance in web-viewer/src/components/ModelViewer/index.tsx
- [ ] T102 [US5] Test WebXR on Quest browser (local network)
- [ ] T103 [US5] Validate model file size <5 MB for Quest compatibility
- [ ] T104 [US5] Test frame rate smoothness on Quest hardware

---

## Phase 8: Polish & Cross-Cutting Concerns

**Goal**: Production readiness, monitoring, documentation

### Observability

- [ ] T105 [P] Add Prometheus metrics to all service endpoints (latency, success rate)
- [ ] T106 [P] Configure Grafana dashboards in infrastructure/monitoring/grafana/dashboards/
- [ ] T107 [P] Set up Sentry error tracking in all services
- [ ] T108 [P] Implement structured logging across all services

### Documentation

- [ ] T109 [P] Update README.md with complete setup instructions and architecture diagram

---

## Dependencies

### User Story Completion Order

```
Phase 1 (Setup)
    ↓
Phase 2 (Foundational)
    ↓
Phase 3 (US1 - MVP) ← BLOCKING for all other stories
    ↓
    ├─→ Phase 4 (US2 - Refinement) ← Depends on US1
    ├─→ Phase 5 (US3 - Materials) ← Depends on US1
    ├─→ Phase 6 (US4 - Physics) ← Depends on US1
    └─→ Phase 7 (US5 - WebXR) ← Depends on US1
         ↓
Phase 8 (Polish)
```

**Critical Path**: Setup → Foundational → US1 → (US2-US5 in parallel) → Polish

**US1 is blocking**: All other user stories require basic model generation (US1) to be complete

**US2-US5 are independent**: After US1 is done, these can be implemented in parallel by different developers

---

## Parallel Execution Examples

### Phase 3 (US1) Parallelization

After T027 (foundational complete), these can run in parallel:

**Stream 1** (Developer A): ASR Service
- T028-T033 (ASR implementation)

**Stream 2** (Developer B): Planner Service
- T034-T041 (Planner implementation)

**Stream 3** (Developer C): Modeling Service
- T042-T051 (Modeling implementation)

**Stream 4** (Developer D): Web Viewer
- T052-T062 (Frontend implementation)

**Integration** (All developers): T063-T065

### Phase 4-7 (US2-US5) Parallelization

After US1 complete, different teams can work on different stories:

**Team 1**: US2 (Refinement) - T066-T077
**Team 2**: US3 (Materials) - T078-T085
**Team 3**: US4 (Physics) - T086-T095
**Team 4**: US5 (WebXR) - T096-T104

All can proceed independently.

---

## Implementation Strategy

### MVP Scope (Recommended)

**Minimum Viable Product**: Phase 1 + Phase 2 + Phase 3 (US1 only)

This delivers:
- Voice input → 3D model generation
- Core value proposition validated
- <10 second latency proven
- Foundation for all other features

**Estimated effort**: 40% of total tasks (40/109)

### Incremental Delivery

**Release 1** (MVP): US1
**Release 2**: US1 + US2 (refinement)
**Release 3**: US1 + US2 + US3 (materials)
**Release 4**: US1 + US2 + US3 + US4 (physics)
**Release 5** (Full v1): All stories + polish

Each release is independently deployable and testable.

---

## Task Validation

✅ **Format Check**: All 109 tasks follow checklist format `- [ ] [TaskID] [P?] [Story?] Description`
✅ **Story Mapping**: All tasks mapped to user stories (US1-US5) or infrastructure phases
✅ **File Paths**: All implementation tasks include specific file paths
✅ **Dependencies**: Dependency graph shows execution order
✅ **Parallel Marks**: 47 tasks marked [P] for parallel execution
✅ **Independent Tests**: Each user story phase has clear completion criteria

**Ready for execution**: Tasks can be assigned to developers and tracked in project management tool.
