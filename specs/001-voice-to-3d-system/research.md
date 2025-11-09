# Technology Research & Decisions

**Feature**: Voice-to-3D Progressive Modeling System
**Date**: 2025-11-07
**Purpose**: Resolve technical unknowns from plan.md Technical Context section

## Research Tasks

### 1. Language & Framework Choices

#### Decision: Python 3.11+ for backend services, TypeScript for frontend

**Rationale**:
- **Python for services**: Mature ecosystem for ML/NL processing, good speech recognition libraries (faster-whisper), LLM integration (OpenAI, Anthropic SDKs), scientific computing (NumPy for 3D math)
- **TypeScript for web-viewer**: Type safety for complex 3D operations, excellent three.js TypeScript support, WebXR APIs well-documented in TS, React/Vue/Vite ecosystem

**Alternatives considered**:
- **Rust for 3D service**: Better performance but steeper learning curve, smaller ecosystem for 3D tooling
- **JavaScript for all**: No type safety would be risky for complex 3D math and API contracts
- **Go for services**: Good performance but weaker ML/NL ecosystem compared to Python

**Implementation notes**:
- Use Python 3.11+ (pattern matching, performance improvements)
- Use TypeScript 5.0+ with strict mode
- FastAPI for Python services (async, OpenAPI auto-generation)
- Vite + React for frontend (fast dev, good WebXR examples)

---

### 2. Speech Recognition (ASR)

#### Decision: faster-whisper (CTranslate2 optimized Whisper)

**Rationale**:
- **Performance**: 4x faster than openai/whisper, lower memory usage
- **Quality**: Same accuracy as OpenAI Whisper (state-of-the-art)
- **Streaming support**: Can provide partial transcripts for real-time feedback
- **Self-hosted**: No API costs, data privacy, no rate limits
- **Model sizes**: Can use `medium` or `large-v3` depending on hardware

**Alternatives considered**:
- **OpenAI Whisper API**: Simpler but API costs, rate limits, network dependency
- **Google Speech-to-Text**: Good quality but vendor lock-in, costs
- **Mozilla DeepSpeech**: Open source but deprecated, lower quality
- **Vosk**: Lightweight but lower accuracy than Whisper

**Implementation notes**:
- Use `faster_whisper` Python library
- Support WebSocket streaming for real-time partial transcripts
- Implement VAD (Voice Activity Detection) for sentence segmentation
- Start with `medium` model, upgrade to `large-v3` if quality issues

---

### 3. Natural Language Processing (NL → 3D Parameters)

#### Decision: LLM API (OpenAI GPT-4 or Anthropic Claude) with structured output

**Rationale**:
- **Complexity**: Parsing free-form 3D descriptions requires advanced language understanding
- **Structured output**: Modern LLMs support JSON mode/function calling for reliable parameter extraction
- **Iteration speed**: No need to train custom models, can refine prompts quickly
- **Quality**: State-of-the-art understanding of spatial relationships and object descriptions

**Alternatives considered**:
- **Rule-based NLP (spaCy + custom rules)**: Too brittle for free-form input, misses nuance
- **Fine-tuned smaller model**: High upfront cost, maintenance burden for v1 proof-of-concept
- **Semantic parsing framework**: Complex to build, LLMs outperform for this use case

**Implementation notes**:
- Use OpenAI GPT-4 with JSON mode or Claude with tool use
- Define JSON schema for 3D parameters (ImagineScript format from original spec)
- Implement prompt engineering for shape extraction, dimension parsing, constraint detection
- Add validation layer to ensure LLM output matches schema before 3D generation

---

### 4. 3D Generation Engine

#### Decision: Blender Python API (bpy) in headless mode

**Rationale**:
- **Feature completeness**: Supports primitives, modifiers, constraints, Geometry Nodes, physics (Bullet)
- **Headless operation**: Can run via `blender --background --python script.py`
- **Export support**: Native glTF, USD/USDZ export with KTX2/Draco compression
- **Physics**: Built-in rigid body simulation (Bullet wrapper)
- **Parametric modeling**: Geometry Nodes enable non-destructive, rule-based modeling
- **Material system**: PBR materials that export to glTF

**Alternatives considered**:
- **OpenSCAD**: Good for parametric but no physics, limited materials, harder to script dynamically
- **Three.js CSG**: Client-side only, no server-side generation, limited operations
- **Custom mesh builder**: Too much work to replicate Blender's feature set
- **CAD kernel (Open CASCADE)**: Over-engineered for proof-of-concept, steep learning curve

**Implementation notes**:
- Run Blender 4.0+ in Docker containers for isolation
- Use `bpy` Python API for all modeling operations
- Store parameters as custom properties on objects for traceability
- Export to glTF 2.0 with KHR_draco_mesh_compression, KHR_texture_basisu, KHR_materials_variants

---

### 5. 3D File Format & Optimization

#### Decision: glTF 2.0 with Draco compression + KTX2 textures

**Rationale**:
- **Standard**: glTF is the "JPEG of 3D", universally supported
- **WebXR**: Native support in three.js and Quest browser
- **Compression**: Draco reduces geometry size by 90%+, KTX2 reduces texture size by 75%+
- **Extensions**: Material variants (KHR_materials_variants), LOD (MSFT_lod) supported
- **Tools**: gltfpack for post-processing optimization

**Alternatives considered**:
- **FBX/OBJ**: Not web-optimized, larger file sizes, no PBR materials
- **USD/USDZ**: Good for DCC interop but less browser support, larger files
- **Custom binary format**: Reinventing the wheel, poor tool ecosystem

**Implementation notes**:
- Export from Blender as `.glb` (binary glTF)
- Enable Draco mesh compression in Blender exporter
- Use Basis Universal for texture compression (KTX2 format)
- Post-process with `gltfpack -tc -cc` for additional optimization
- Target <5 MB per model for Quest compatibility

---

### 6. Web 3D Rendering & WebXR

#### Decision: three.js r160+ with WebXR support

**Rationale**:
- **Maturity**: Industry-standard JavaScript 3D library
- **WebXR**: First-class WebXR support, well-tested on Quest
- **glTF**: Excellent GLTFLoader with Draco/KTX2 support
- **Performance**: Optimized renderer, automatic frustum culling, LOD support
- **Examples**: Extensive WebXR examples and documentation

**Alternatives considered**:
- **Babylon.js**: Also good but smaller ecosystem than three.js
- **A-Frame**: Too opinionated, harder to customize for complex UI
- **PlayCanvas**: More game-engine oriented, overkill for viewer
- **Custom WebGL**: Too much low-level work

**Implementation notes**:
- Use `GLTFLoader` with `DRACOLoader` and `KTX2Loader`
- Implement `VRButton` for WebXR session management
- Use `EffectComposer` for post-processing (optional)
- Target 72Hz on Quest 2, 90Hz on Quest 3
- Implement LOD swapping based on camera distance

---

### 7. Physics Simulation

#### Decision: Blender's Bullet rigid body sim for server-side, cannon-es for optional client preview

**Rationale**:
- **Server-side (Blender/Bullet)**: Authoritative source, high quality, can bake animations
- **Client-side (cannon-es)**: Lightweight preview for interactive drops, non-authoritative
- **Consistency**: Bullet is well-tested, predictable results
- **Export**: Baked physics can be exported as glTF animations

**Alternatives considered**:
- **Client-only physics**: Not deterministic across devices, quality varies
- **Ammo.js**: Bullet port to JS but larger, slower than cannon-es for simple cases
- **PhysX/Havok**: Commercial, overkill for basic rigid body

**Implementation notes**:
- Use Blender's rigid body world for authoritative physics
- Bake 120 frames of simulation (4 seconds at 30 FPS)
- Export baked animation in glTF
- Optionally use cannon-es for client-side "drop test" preview

---

### 8. Storage & Persistence

#### Decision: PostgreSQL for metadata + S3-compatible object storage for model files

**Rationale**:
- **PostgreSQL**: ACID compliance, JSON support (for model metadata), good performance for <50 concurrent users
- **S3/MinIO**: Standard object storage, cheap, scalable, supports presigned URLs for direct download
- **Separation**: Metadata (small, frequently queried) separate from files (large, occasionally accessed)

**Alternatives considered**:
- **MongoDB**: No strong need for document DB, relational model fits user/model/session data
- **SQLite**: Too limited for concurrent writes (10-50 users)
- **Filesystem storage**: No built-in redundancy, harder to scale

**Implementation notes**:
- PostgreSQL 15+ with JSONB columns for flexible metadata
- MinIO for development (S3-compatible), AWS S3 for production
- Store model files in S3 with 7-day lifecycle policy for anonymous users
- Use presigned URLs (15-minute expiry) for secure downloads

---

### 9. User Authentication

#### Decision: JWT tokens with optional OAuth2 (Google/GitHub)

**Rationale**:
- **Anonymous sessions**: Generate JWT with session ID on first visit (no password)
- **Optional accounts**: OAuth2 for low-friction signup (no password management)
- **Stateless**: JWT enables horizontal scaling without session stores
- **Standard**: Well-understood security model

**Alternatives considered**:
- **Session cookies**: Requires server-side session store (Redis), more complex
- **Custom auth**: Reinventing wheel, security risks
- **Email/password**: Friction for proof-of-concept, password management burden

**Implementation notes**:
- Use PyJWT library for token generation/validation
- Anonymous: 7-day expiry on session tokens
- Authenticated: 30-day refresh tokens, 15-minute access tokens
- OAuth2: Authlib for provider integration (Google, GitHub)

---

### 10. Monitoring & Observability

#### Decision: Prometheus + Grafana for metrics, structured logging (JSON) to stdout, Sentry for error tracking

**Rationale**:
- **Prometheus**: Industry standard, excellent for time-series metrics (latency, queue depth, success rates per FR-035-037)
- **Grafana**: Rich visualization, alerting, free tier sufficient for v1
- **Structured logging**: JSON logs easy to parse, ship to aggregator (Loki/CloudWatch)
- **Sentry**: Excellent error tracking, stack traces, user context, free tier

**Alternatives considered**:
- **ELK stack**: Overkill for v1, higher operational overhead
- **DataDog/New Relic**: Commercial, costs add up quickly
- **CloudWatch only**: Vendor lock-in, less flexible querying

**Implementation notes**:
- Use `prometheus_client` Python library for metrics export
- Instrument: request latency (p50/p95/p99), queue depth, concurrent users, success rates
- JSON logging with `structlog` library
- Sentry SDK in each service for automatic error capture
- Grafana dashboards for real-time monitoring

---

### 11. Testing Frameworks

#### Decision: pytest (Python services) + Vitest (TypeScript frontend) + Playwright (E2E)

**Rationale**:
- **pytest**: De facto standard for Python, excellent fixtures, parametrization, async support
- **Vitest**: Fast, Vite-native, compatible with Jest APIs, good TS support
- **Playwright**: Best-in-class E2E testing, supports WebXR emulation via Chrome DevTools Protocol

**Alternatives considered**:
- **unittest (Python)**: More verbose, less powerful than pytest
- **Jest (frontend)**: Slower than Vitest, extra config for Vite projects
- **Cypress**: Less flexible than Playwright for custom browser scenarios

**Implementation notes**:
- pytest with pytest-asyncio for async tests
- Contract tests using OpenAPI spec validation (schemathesis)
- Vitest for component unit tests, React Testing Library for integration
- Playwright for full user flows (voice → model → VR)

---

## Summary of Decisions

| Component | Technology | Version |
|-----------|------------|---------|
| **Backend Language** | Python | 3.11+ |
| **Backend Framework** | FastAPI | 0.104+ |
| **Frontend Language** | TypeScript | 5.0+ |
| **Frontend Framework** | React + Vite | React 18, Vite 5 |
| **Speech Recognition** | faster-whisper | Latest (CTranslate2) |
| **NL Processing** | OpenAI GPT-4 / Claude | API (latest) |
| **3D Engine** | Blender (bpy) | 4.0+ |
| **3D Format** | glTF 2.0 + Draco | glTF 2.0 spec |
| **Web 3D** | three.js | r160+ |
| **WebXR** | three.js VRButton | Built-in |
| **Physics (server)** | Blender Bullet | Built-in |
| **Physics (client)** | cannon-es | Latest (optional) |
| **Database** | PostgreSQL | 15+ |
| **Object Storage** | MinIO/S3 | S3 API compatible |
| **Auth** | JWT + OAuth2 | PyJWT, Authlib |
| **Metrics** | Prometheus + Grafana | Latest |
| **Logging** | structlog (JSON) | Latest |
| **Error Tracking** | Sentry | SDK latest |
| **Testing (Python)** | pytest | Latest |
| **Testing (TypeScript)** | Vitest | Latest |
| **Testing (E2E)** | Playwright | Latest |

## Resolved Clarifications

All "NEEDS CLARIFICATION" items from plan.md Technical Context have been resolved:

- ✅ **Language/Version**: Python 3.11+, TypeScript 5.0+
- ✅ **Primary Dependencies**: faster-whisper, LLM API, Blender, three.js, FastAPI, React
- ✅ **Storage**: PostgreSQL + S3/MinIO
- ✅ **Testing**: pytest, Vitest, Playwright

## Next Steps

Proceed to Phase 1:
1. Generate data-model.md from spec entities
2. Create API contracts in `/contracts/` directory
3. Generate quickstart.md for developer onboarding
4. Update agent context with technology choices
