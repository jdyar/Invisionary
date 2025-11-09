# Implementation Plan: Voice-to-3D Progressive Modeling System

**Branch**: `001-voice-to-3d-system` | **Date**: 2025-11-07 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-voice-to-3d-system/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

Build a voice-to-3D system that converts speech into progressively refined 3D models viewable in browsers and VR. Users speak descriptions (e.g., "rocket with four fins"), and the system generates block-out geometry within 10 seconds, refines it within 60 seconds, supports physics simulation, material variants, and WebXR viewing on Quest. The system supports anonymous sessions (7-day storage) and optional accounts (permanent storage), handles 10-50 concurrent users, and includes auto-retry with local draft preservation for network failures.

## Technical Context

**Language/Version**: NEEDS CLARIFICATION (Python for services, JavaScript/TypeScript for frontend likely)
**Primary Dependencies**: NEEDS CLARIFICATION (Speech recognition library, LLM API, 3D engine, WebXR framework)
**Storage**: NEEDS CLARIFICATION (Database for user accounts and model metadata, object storage for model files)
**Testing**: NEEDS CLARIFICATION (Framework depends on language choices)
**Target Platform**: Web (browsers + Meta Quest browser for WebXR)
**Project Type**: Multi-service web application (speech service, NL processing, 3D generation, web viewer)
**Performance Goals**:
- Speech transcription: Real-time streaming
- Block-out generation: <10 seconds end-to-end
- Refinement: <60 seconds per pass
- Physics simulation: <5 seconds for up to 20 parts
- Material switching: <1 second
- WebXR frame rate: Smooth (target 60+ FPS on Quest)

**Constraints**:
- Model file size: <5 MB for Quest compatibility
- Concurrent users: 10-50 without degradation
- Auto-retry: 3 attempts with exponential backoff
- Storage: 7-day retention for anonymous, permanent for authenticated
- Network: Not offline-capable (requires connectivity for processing)

**Scale/Scope**:
- Proof-of-concept scale (10-50 concurrent users)
- Support for basic primitives (box, cylinder, cone, sphere)
- Progressive refinement (3+ passes)
- At least 2 material variants per model
- LOD support for performance

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

**Note**: Constitution file contains placeholder template. For this v1 proof-of-concept, we'll apply standard engineering principles:
- Service separation (ASR, NL processing, 3D generation, web viewer)
- Contract-based communication (APIs between services)
- Test coverage for critical paths
- Monitoring/observability per FR-034 through FR-037

**Gates**:
- ✅ **Service Modularity**: Multi-service architecture with clear boundaries (speech, NL, 3D, viewer)
- ✅ **API Contracts**: Define contracts for inter-service communication before implementation
- ✅ **Testing Strategy**: Contract tests for APIs, integration tests for end-to-end flows, unit tests for business logic
- ✅ **Observability**: Logging, error tracking, and metrics per requirements FR-034-037
- ✅ **Technology Choices**: All clarifications resolved in research.md (Phase 0)

**Re-evaluation after Phase 1**: ✅ **PASSED**
- API contracts defined in `/contracts/` directory with REST endpoints, error formats, retry behavior
- Data model defined in `data-model.md` with 7 entities, validation rules, relationships
- Testing strategy documented in quickstart.md (pytest, Vitest, Playwright, contract tests)
- All contracts are testable via schemathesis and OpenAPI validators
- Technology stack finalized: Python 3.11+, TypeScript 5.0+, FastAPI, React, three.js, Blender, PostgreSQL, S3

## Project Structure

### Documentation (this feature)

```text
specs/001-voice-to-3d-system/
├── spec.md              # Feature specification (✅ complete)
├── plan.md              # This file (✅ complete)
├── research.md          # Phase 0 output (✅ complete)
├── data-model.md        # Phase 1 output (✅ complete)
├── quickstart.md        # Phase 1 output (✅ complete)
├── contracts/           # Phase 1 output (✅ complete)
│   └── README.md        # API contract documentation
└── tasks.md             # Phase 2 output (/speckit.tasks command - PENDING)
```

### Source Code (repository root)

```text
services/
├── asr-service/              # Speech-to-text service
│   ├── src/
│   │   ├── transcription/    # ASR processing
│   │   ├── streaming/        # WebSocket/streaming support
│   │   └── api/              # REST/WebSocket endpoints
│   └── tests/
│       ├── contract/
│       ├── integration/
│       └── unit/
│
├── planner-service/          # Natural language to 3D parameters
│   ├── src/
│   │   ├── nl_processor/     # NL parsing and extraction
│   │   ├── parameter_builder/ # Build 3D parameters from NL
│   │   ├── validation/       # Schema validation
│   │   └── api/              # REST endpoints
│   └── tests/
│
├── modeling-service/         # 3D model generation
│   ├── src/
│   │   ├── primitives/       # Basic shape generation
│   │   ├── assembly/         # Combine primitives
│   │   ├── refinement/       # Progressive detail passes
│   │   ├── physics/          # Physics calculations
│   │   ├── materials/        # Material variants
│   │   ├── export/           # Model export (glTF, etc.)
│   │   └── api/              # REST endpoints
│   └── tests/
│
└── storage-service/          # User accounts and model persistence
    ├── src/
    │   ├── accounts/         # User account management
    │   ├── sessions/         # Anonymous session tracking
    │   ├── models/           # Model metadata and storage
    │   ├── cleanup/          # 7-day expiration job
    │   └── api/              # REST endpoints
    └── tests/

web-viewer/                   # Frontend application
├── src/
│   ├── components/
│   │   ├── VoiceInput/       # Microphone and speech capture
│   │   ├── ModelViewer/      # 3D visualization (three.js)
│   │   ├── MaterialSelector/ # Material variant UI
│   │   ├── PhysicsControls/  # Physics simulation UI
│   │   └── WebXRViewer/      # VR mode
│   ├── services/
│   │   ├── api-client/       # Backend API integration
│   │   ├── model-loader/     # glTF loading and caching
│   │   ├── session-manager/  # Browser session persistence
│   │   └── retry-handler/    # Auto-retry with exponential backoff
│   ├── pages/
│   │   ├── Home/             # Landing/creation page
│   │   ├── ModelEditor/      # Main editing interface
│   │   ├── Gallery/          # User's saved models
│   │   └── Account/          # Optional account management
│   └── utils/
└── tests/
    ├── e2e/                  # End-to-end user flows
    ├── integration/          # Component integration
    └── unit/                 # Component unit tests

infrastructure/
├── docker/                   # Service containerization
├── monitoring/               # Logging, metrics, alerting config
└── deployment/               # Deployment scripts and configs

shared/
└── schemas/                  # Shared data contracts (OpenAPI, JSON Schema)
```

**Structure Decision**: Multi-service web application architecture chosen because:
1. Clear separation of concerns (ASR, NL processing, 3D generation, storage, web UI)
2. Independent scaling (3D generation is compute-intensive, viewer is client-heavy)
3. Technology flexibility (different languages/frameworks per service)
4. Proof-of-concept can start with subset of services
5. Aligns with microservices best practices for scalability

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

No violations requiring justification. Multi-service architecture is appropriate for:
- Distinct processing domains (speech, NL, 3D, rendering)
- Different performance characteristics (CPU-intensive vs. I/O-bound)
- Independent deployment and scaling needs
- Proof-of-concept can validate architecture before full build-out
