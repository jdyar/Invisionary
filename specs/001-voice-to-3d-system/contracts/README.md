# API Contracts

**Feature**: Voice-to-3D Progressive Modeling System
**Date**: 2025-11-07
**Purpose**: Define REST API contracts for inter-service communication

## Overview

This directory contains OpenAPI 3.0 specifications for each service in the voice-to-3D system. All services expose REST APIs with JSON payloads. WebSocket endpoints are documented separately.

## Service Inventory

| Service | Port | Purpose | Contract File |
|---------|------|---------|---------------|
| ASR Service | 8001 | Speech-to-text transcription | [asr-service.yaml](./asr-service.yaml) |
| Planner Service | 8002 | NL → 3D parameters | [planner-service.yaml](./planner-service.yaml) |
| Modeling Service | 8003 | 3D model generation | [modeling-service.yaml](./modeling-service.yaml) |
| Storage Service | 8004 | User accounts & persistence | [storage-service.yaml](./storage-service.yaml) |
| Web Viewer | 3000 | Frontend application | (Client-side, uses above APIs) |

## Common Patterns

### Authentication

All services except ASR use JWT tokens for authentication:

```http
Authorization: Bearer <jwt_token>
```

**Token types**:
- Anonymous session: 7-day expiry, no user linkage
- Authenticated user: 30-day refresh + 15-min access tokens

### Error Responses

Standard error format across all services:

```json
{
  "error": {
    "code": "MODEL_TOO_LARGE",
    "message": "Model file size 6.2MB exceeds 5MB limit",
    "details": {
      "actual_size_bytes": 6502400,
      "max_size_bytes": 5242880
    },
    "request_id": "uuid-for-tracing"
  }
}
```

**HTTP status codes**:
- `200 OK`: Success
- `201 Created`: Resource created
- `400 Bad Request`: Invalid input
- `401 Unauthorized`: Missing/invalid auth token
- `404 Not Found`: Resource not found
- `409 Conflict`: Constraint violation
- `422 Unprocessable Entity`: Valid format but semantic errors
- `429 Too Many Requests`: Rate limit exceeded
- `500 Internal Server Error`: Server failure
- `503 Service Unavailable`: Service overloaded

### Retry Behavior

Clients must implement exponential backoff per FR-030:

- Max retries: 3
- Initial delay: 1 second
- Backoff multiplier: 2x
- Max delay: 8 seconds

**Retriable errors**: 429, 500, 503
**Non-retriable errors**: 400, 401, 404, 409, 422

### Pagination

List endpoints support cursor-based pagination:

```http
GET /api/v1/models?limit=20&cursor=eyJpZCI6IjEyMyJ9
```

Response:

```json
{
  "data": [...],
  "pagination": {
    "next_cursor": "eyJpZCI6IjE0MyJ9",
    "has_more": true
  }
}
```

---

## ASR Service API

**Base URL**: `http://asr-service:8001/api/v1`

### POST /transcribe

Start speech transcription (streaming via WebSocket upgrade).

**Request**:
```http
POST /api/v1/transcribe
Content-Type: application/json

{
  "language": "en",
  "enable_vad": true,
  "partial_results": true
}
```

**WebSocket Messages** (after upgrade):

Client → Server (audio chunks):
```json
{
  "type": "audio_chunk",
  "data": "<base64_encoded_audio>",
  "format": "wav",
  "sample_rate": 16000
}
```

Server → Client (partial transcript):
```json
{
  "type": "partial",
  "text": "build a simple rocket",
  "confidence": 0.87,
  "timestamp_ms": 1234
}
```

Server → Client (final transcript):
```json
{
  "type": "final",
  "text": "build a simple rocket about knee high with four fins",
  "confidence": 0.92,
  "segments": [
    {"text": "build a simple rocket", "start_ms": 0, "end_ms": 1200},
    {"text": "about knee high with four fins", "start_ms": 1300, "end_ms": 3400}
  ]
}
```

---

## Planner Service API

**Base URL**: `http://planner-service:8002/api/v1`

### POST /parse

Convert natural language to 3D parameters.

**Request**:
```http
POST /api/v1/parse
Authorization: Bearer <token>
Content-Type: application/json

{
  "text": "build a simple rocket about knee high with four fins",
  "units_preference": "metric"
}
```

**Response** (200 OK):
```json
{
  "parameters": {
    "scene": {"units": "meter"},
    "objects": [
      {
        "id": "rocket_body",
        "type": "assembly",
        "children": [
          {"id": "body", "primitive": "cylinder", "h": 0.6, "r": 0.08, "segments": 32},
          {"id": "nose", "primitive": "cone", "h": 0.15, "r": 0.08},
          {"id": "fin_*", "primitive": "box", "w": 0.01, "h": 0.1, "d": 0.05, "count": 4, "radial": true}
        ],
        "constraints": [
          {"type": "align", "a": "fin_*", "b": "body", "axis": "Z", "offset": -0.25}
        ]
      }
    ]
  },
  "confidence": 0.89,
  "clarifications_needed": []
}
```

**Response with clarification** (200 OK):
```json
{
  "parameters": null,
  "confidence": 0.45,
  "clarifications_needed": [
    {
      "question": "What color should the rocket be?",
      "options": ["red", "white", "silver", "other"],
      "context": "Material selection"
    }
  ]
}
```

### POST /parse/clarify

Provide answers to clarifying questions.

**Request**:
```http
POST /api/v1/parse/clarify
Authorization: Bearer <token>
Content-Type: application/json

{
  "original_text": "build a simple rocket about knee high with four fins",
  "clarifications": [
    {"question": "What color should the rocket be?", "answer": "red"}
  ]
}
```

**Response**: Same format as `/parse`

---

## Modeling Service API

**Base URL**: `http://modeling-service:8003/api/v1`

### POST /models

Generate a 3D model from parameters.

**Request**:
```http
POST /api/v1/models
Authorization: Bearer <token>
Content-Type: application/json

{
  "parameters": { /* ImagineScript JSON from planner */ },
  "refinement_level": "L0_BLOCKOUT",
  "generate_lods": true,
  "material_variants": ["default", "metallic"]
}
```

**Response** (201 Created):
```json
{
  "model_id": "uuid-123",
  "status": "generating",
  "estimated_time_seconds": 8,
  "poll_url": "/api/v1/models/uuid-123/status"
}
```

### GET /models/{id}/status

Poll model generation status.

**Response** (200 OK, still generating):
```json
{
  "model_id": "uuid-123",
  "status": "generating",
  "progress_percent": 65,
  "current_stage": "applying_constraints"
}
```

**Response** (200 OK, complete):
```json
{
  "model_id": "uuid-123",
  "status": "ready",
  "refinement_level": "L0_BLOCKOUT",
  "file_url": "https://storage.example.com/models/uuid-123.glb",
  "thumbnail_url": "https://storage.example.com/thumbnails/uuid-123.png",
  "file_size_bytes": 2451200,
  "vertex_count": 1842,
  "primitive_count": 3,
  "material_variants": ["default", "metallic"],
  "lods": ["L0", "L1", "L2"]
}
```

### POST /models/{id}/refine

Apply refinement pass to existing model.

**Request**:
```http
POST /api/v1/models/uuid-123/refine
Authorization: Bearer <token>
Content-Type: application/json

{
  "operation": "FILLET",
  "targets": ["nose"],
  "parameters": {
    "radius": 0.02
  }
}
```

**Response** (202 Accepted):
```json
{
  "model_id": "uuid-123",
  "refinement_pass_id": "pass-456",
  "status": "refining",
  "estimated_time_seconds": 45
}
```

### POST /models/{id}/physics

Calculate physics properties and run simulation.

**Request**:
```http
POST /api/v1/models/uuid-123/physics
Authorization: Bearer <token>
Content-Type: application/json

{
  "material_density_kg_m3": 2700,
  "simulate": true,
  "simulation_frames": 120
}
```

**Response** (200 OK):
```json
{
  "mass_kg": 1.35,
  "center_of_mass": {"x": 0.0, "y": 0.0, "z": 0.15},
  "is_stable": true,
  "simulation_url": "https://storage.example.com/sims/uuid-123.glb"
}
```

---

## Storage Service API

**Base URL**: `http://storage-service:8004/api/v1`

### POST /sessions

Create anonymous session or authenticate user.

**Request** (anonymous):
```http
POST /api/v1/sessions
Content-Type: application/json

{
  "type": "anonymous"
}
```

**Response** (201 Created):
```json
{
  "session_id": "uuid-789",
  "session_token": "jwt-token-here",
  "expires_at": "2025-11-14T12:00:00Z",
  "is_anonymous": true
}
```

**Request** (OAuth):
```http
POST /api/v1/sessions
Content-Type: application/json

{
  "type": "oauth",
  "provider": "google",
  "code": "auth-code-from-oauth-flow"
}
```

**Response** (201 Created):
```json
{
  "session_id": "uuid-790",
  "session_token": "jwt-token-here",
  "refresh_token": "refresh-jwt-here",
  "expires_at": "2025-12-07T12:00:00Z",
  "is_anonymous": false,
  "user": {
    "id": "user-uuid",
    "email": "user@example.com"
  }
}
```

### GET /models

List user's saved models.

**Request**:
```http
GET /api/v1/models?limit=20&cursor=abc123
Authorization: Bearer <token>
```

**Response** (200 OK):
```json
{
  "data": [
    {
      "id": "uuid-123",
      "name": "My Rocket",
      "thumbnail_url": "...",
      "created_at": "2025-11-07T10:30:00Z",
      "refinement_level": "L1_REFINED",
      "expires_at": null
    }
  ],
  "pagination": {
    "next_cursor": "def456",
    "has_more": true
  }
}
```

### DELETE /models/{id}

Delete a model (authenticated users only).

**Request**:
```http
DELETE /api/v1/models/uuid-123
Authorization: Bearer <token>
```

**Response** (204 No Content)

---

## Contract Testing

Each service must provide contract tests that verify:

1. **Schema compliance**: Responses match OpenAPI spec
2. **Error handling**: Correct status codes and error format
3. **Authentication**: Proper token validation
4. **Idempotency**: Safe retries for retriable operations

**Tools**:
- Python: `schemathesis` for OpenAPI testing
- TypeScript: `openapi-typescript` for type generation

**CI Integration**:
- Contract tests run on every PR
- Breaking changes flagged automatically
- Versioned APIs (v1, v2) for backwards compatibility

---

## Next Steps

1. Generate full OpenAPI 3.0 YAML specs for each service
2. Use `openapi-generator` to create client SDKs
3. Implement contract test suites
4. Set up API versioning strategy
