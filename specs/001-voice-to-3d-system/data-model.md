# Data Model

**Feature**: Voice-to-3D Progressive Modeling System
**Date**: 2025-11-07
**Source**: Derived from spec.md Key Entities section and functional requirements

## Overview

This document defines the core data entities for the voice-to-3D system, their attributes, relationships, and validation rules. All entities are technology-agnostic; implementation details (SQL schema, JSON serialization) are determined during implementation.

---

## Entity Definitions

### 1. User Account

**Description**: Represents an optional authenticated user account for saving work permanently.

**Attributes**:
- `id` (UUID): Unique identifier
- `email` (String, unique): User's email address
- `oauth_provider` (String, nullable): OAuth provider name (e.g., "google", "github")
- `oauth_id` (String, nullable): Provider-specific user ID
- `created_at` (Timestamp): Account creation time
- `last_login_at` (Timestamp): Most recent login time
- `preferences` (JSON, nullable): User preferences (theme, default units, etc.)

**Relationships**:
- One-to-many with `3D Model` (user owns multiple models)
- One-to-many with `Voice Input Session` (user has multiple sessions)

**Validation Rules**:
- `email` must be valid email format
- `email` must be unique across all accounts
- If `oauth_provider` is set, `oauth_id` must also be set
- `created_at` cannot be in the future

**State Transitions**: N/A (no complex state machine)

---

### 2. Voice Input Session

**Description**: Represents a user interaction session, either anonymous or authenticated.

**Attributes**:
- `id` (UUID): Unique identifier
- `user_id` (UUID, nullable): Foreign key to User Account (null for anonymous)
- `session_token` (String): JWT token for session authentication
- `created_at` (Timestamp): Session creation time
- `expires_at` (Timestamp): Session expiration time
- `is_anonymous` (Boolean): True if session is not linked to account
- `transcription_history` (JSON Array): List of transcribed speech inputs
- `clarification_history` (JSON Array): List of Q&A pairs for ambiguous inputs
- `active_model_id` (UUID, nullable): Currently active model in this session

**Relationships**:
- Many-to-one with `User Account` (optional, null for anonymous)
- One-to-many with `3D Model` (session creates multiple models)

**Validation Rules**:
- If `is_anonymous` is true, `user_id` must be null
- If `is_anonymous` is false, `user_id` must be set
- `expires_at` must be after `created_at`
- Anonymous sessions: `expires_at` = `created_at` + 7 days
- Authenticated sessions: `expires_at` = `created_at` + 30 days

**State Transitions**:
- `ACTIVE` → `EXPIRED` (when current time > `expires_at`)

---

### 3. 3D Model

**Description**: Represents a generated three-dimensional object with multiple refinement levels.

**Attributes**:
- `id` (UUID): Unique identifier
- `session_id` (UUID): Foreign key to Voice Input Session
- `user_id` (UUID, nullable): Foreign key to User Account (null for anonymous)
- `name` (String): User-provided or auto-generated name
- `description` (Text, nullable): Free-form description
- `created_at` (Timestamp): Model creation time
- `updated_at` (Timestamp): Most recent update time
- `expires_at` (Timestamp, nullable): Expiration time (set for anonymous users)
- `refinement_level` (Enum): Current level ("L0_BLOCKOUT", "L1_REFINED", "L2_DETAILED")
- `geometry_url` (String): S3 URL to glTF file
- `thumbnail_url` (String, nullable): S3 URL to thumbnail image
- `file_size_bytes` (Integer): Size of glTF file in bytes
- `vertex_count` (Integer): Number of vertices in mesh
- `primitive_count` (Integer): Number of primitive parts
- `parameters` (JSON): Original parameters extracted from NL input
- `material_variants` (JSON Array): List of available material variants

**Relationships**:
- Many-to-one with `Voice Input Session` (multiple models per session)
- Many-to-one with `User Account` (optional, null for anonymous)
- One-to-many with `Refinement Pass` (model has multiple refinement passes)
- One-to-one with `Physics Properties` (optional, null if physics not calculated)
- Many-to-many with `Material Variant` (model can use multiple materials)
- One-to-many with `Spatial Constraint` (model has multiple constraints)

**Validation Rules**:
- `file_size_bytes` must be ≤ 5 MB (5,242,880 bytes) for Quest compatibility
- `refinement_level` must be one of: "L0_BLOCKOUT", "L1_REFINED", "L2_DETAILED"
- `updated_at` must be ≥ `created_at`
- If `user_id` is null (anonymous), `expires_at` must be set to `created_at` + 7 days
- If `user_id` is set (authenticated), `expires_at` must be null (permanent storage)
- `material_variants` must contain at least 2 items (per FR-009)

**State Transitions**:
- `GENERATING` → `READY` (when generation completes)
- `READY` → `REFINING` (when refinement starts)
- `REFINING` → `READY` (when refinement completes)
- `READY` → `EXPIRED` (when anonymous model expires)

---

### 4. Refinement Pass

**Description**: Represents a progressive improvement step applied to a 3D model.

**Attributes**:
- `id` (UUID): Unique identifier
- `model_id` (UUID): Foreign key to 3D Model
- `pass_number` (Integer): Sequential pass number (1, 2, 3, ...)
- `operation_type` (Enum): Type of refinement ("FILLET", "SMOOTH", "BOOLEAN", "SUBDIVISION", "CONSTRAINT", "DETAIL")
- `target_elements` (JSON Array): List of primitives/parts targeted by this pass
- `parameters` (JSON): Operation-specific parameters (e.g., fillet radius, subdivision level)
- `applied_at` (Timestamp): When pass was applied
- `generation_time_seconds` (Float): How long this pass took to compute

**Relationships**:
- Many-to-one with `3D Model` (multiple passes per model)

**Validation Rules**:
- `pass_number` must be ≥ 1
- `pass_number` must be sequential within a model (no gaps)
- `operation_type` must be valid enum value
- `generation_time_seconds` must be > 0 and < 60 seconds (per SC-003)

**State Transitions**: N/A (immutable once applied)

---

### 5. Spatial Constraint

**Description**: Represents a spatial relationship or constraint between model parts.

**Attributes**:
- `id` (UUID): Unique identifier
- `model_id` (UUID): Foreign key to 3D Model
- `constraint_type` (Enum): Type of constraint ("ALIGN", "SYMMETRY", "RADIAL", "CONCENTRIC", "EQUAL", "OFFSET")
- `source_parts` (JSON Array): IDs of source primitives/parts
- `target_parts` (JSON Array): IDs of target primitives/parts
- `axis` (Enum, nullable): Axis for alignment/symmetry ("X", "Y", "Z")
- `offset` (Float, nullable): Offset distance for offset constraints
- `count` (Integer, nullable): Repetition count for radial patterns
- `parameters` (JSON): Constraint-specific parameters

**Relationships**:
- Many-to-one with `3D Model` (multiple constraints per model)

**Validation Rules**:
- `constraint_type` must be valid enum value
- If `constraint_type` is "RADIAL", `count` must be ≥ 2
- If `constraint_type` is "ALIGN" or "SYMMETRY", `axis` must be set
- `source_parts` and `target_parts` arrays must not be empty

**State Transitions**: N/A (immutable once defined)

---

### 6. Material Variant

**Description**: Represents a surface appearance option for a model.

**Attributes**:
- `id` (UUID): Unique identifier
- `name` (String): Display name (e.g., "Brushed Aluminum", "Painted Red")
- `color_hex` (String): Primary color in hex format (#RRGGBB)
- `metallic` (Float): Metallic value [0.0, 1.0]
- `roughness` (Float): Roughness value [0.0, 1.0]
- `texture_url` (String, nullable): Optional texture image URL
- `normal_map_url` (String, nullable): Optional normal map URL
- `is_default` (Boolean): Whether this is the default material

**Relationships**:
- Many-to-many with `3D Model` (variant can be used by multiple models)

**Validation Rules**:
- `color_hex` must match pattern `^#[0-9A-Fa-f]{6}$`
- `metallic` must be in range [0.0, 1.0]
- `roughness` must be in range [0.0, 1.0]
- Exactly one variant per model must have `is_default` = true

**State Transitions**: N/A (variants are predefined)

---

### 7. Physics Properties

**Description**: Represents calculated physical characteristics for a 3D model.

**Attributes**:
- `id` (UUID): Unique identifier
- `model_id` (UUID): Foreign key to 3D Model (one-to-one)
- `mass_kg` (Float): Calculated mass in kilograms
- `center_of_mass_x` (Float): X coordinate of center of mass
- `center_of_mass_y` (Float): Y coordinate of center of mass
- `center_of_mass_z` (Float): Z coordinate of center of mass
- `collision_shape` (Enum): Collision approximation ("CONVEX_HULL", "MESH", "BOX", "SPHERE")
- `material_density` (Float): Assumed material density (kg/m³)
- `simulation_frames` (Integer): Number of baked physics frames
- `simulation_url` (String, nullable): S3 URL to baked animation (glTF)
- `is_stable` (Boolean): Whether object is balanced/stable under gravity

**Relationships**:
- One-to-one with `3D Model` (optional)

**Validation Rules**:
- `mass_kg` must be > 0
- `material_density` must be > 0
- `simulation_frames` must be ≥ 30 and ≤ 120 (1-4 seconds at 30 FPS)
- If `simulation_url` is set, `simulation_frames` must be > 0

**State Transitions**:
- `NOT_CALCULATED` → `CALCULATING` (when physics simulation starts)
- `CALCULATING` → `READY` (when simulation completes, SC-008: <5 seconds)

---

## Entity Relationship Diagram (ASCII)

```
┌─────────────────┐
│  User Account   │
│   (optional)    │
└────────┬────────┘
         │ 1
         │
         │ *
┌────────▼────────────┐       ┌────────────────────┐
│ Voice Input Session │───────│    3D Model        │
│   (anonymous or     │ 1   * │ (L0/L1/L2 levels)  │
│    authenticated)   │       └──────────┬─────────┘
└─────────────────────┘                  │
                                         │ 1
                    ┌────────────────────┼────────────────────┐
                    │                    │                    │
                    │ *                  │ *                  │ 1 (optional)
         ┌──────────▼──────────┐  ┌──────▼──────────┐  ┌──────▼──────────┐
         │  Refinement Pass    │  │    Spatial      │  │    Physics      │
         │  (fillet, smooth)   │  │   Constraint    │  │   Properties    │
         └─────────────────────┘  │ (align, radial) │  │ (mass, CoM)     │
                                  └─────────────────┘  └─────────────────┘

                    ┌────────────────────┐
                    │ Material Variant   │
                    │ (brushed, painted) │
                    └────────────────────┘
                             ▲
                             │ *:*
                             │
                    ┌────────┴────────┐
                    │   3D Model      │
                    └─────────────────┘
```

---

## Data Volume Estimates (v1 Proof-of-Concept)

| Entity | Estimated Count | Growth Rate |
|--------|----------------|-------------|
| User Accounts | 10-50 | Low (v1 is pilot) |
| Sessions (active) | 10-50 concurrent | Steady |
| Sessions (total) | 100-500 | ~10/day |
| 3D Models (active) | 100-1000 | ~20/day |
| 3D Models (expired) | Auto-deleted after 7d | N/A |
| Refinement Passes | 3-10 per model | 3x model count |
| Spatial Constraints | 2-5 per model | 3x model count |
| Material Variants | 5-10 predefined | Static |
| Physics Properties | 50% of models | 50% of model count |

**Storage estimate**:
- Metadata (PostgreSQL): ~1 MB for 1000 models
- Model files (S3): ~2.5 MB avg × 1000 models = 2.5 GB (with auto-expiry)

---

## Indexing Strategy (Implementation Guidance)

**Primary Keys**: All entities use UUID for `id`

**Foreign Key Indexes**:
- `voice_input_session.user_id` → `user_account.id`
- `3d_model.session_id` → `voice_input_session.id`
- `3d_model.user_id` → `user_account.id`
- `refinement_pass.model_id` → `3d_model.id`
- `spatial_constraint.model_id` → `3d_model.id`
- `physics_properties.model_id` → `3d_model.id` (unique)

**Query Optimization Indexes**:
- `3d_model.expires_at` (for cleanup job, find expiring models)
- `3d_model.user_id, 3d_model.created_at` (for user gallery, ordered by date)
- `voice_input_session.session_token` (for auth lookups)
- `user_account.email` (unique index, for login)

---

## Data Retention & Cleanup

Per specification requirements:

**Anonymous Models**:
- Created with `expires_at` = `created_at` + 7 days
- Daily cleanup job deletes models where `expires_at` < NOW()
- S3 lifecycle policy auto-deletes associated files after 7 days

**Authenticated Models**:
- `expires_at` is null (permanent storage)
- No automatic deletion
- User can manually delete via API

**Sessions**:
- Anonymous sessions expire after 7 days
- Authenticated sessions expire after 30 days (refresh tokens extend)
- Cleanup job deletes expired sessions daily

**Audit/Logging**:
- Deletion events logged for compliance
- Metrics track: models created, models expired, storage usage

---

## Validation Summary

All functional requirements mapped to data model constraints:

| Requirement | Validation |
|-------------|------------|
| FR-009 | Material variants: ≥2 per model |
| FR-015 | File size: ≤5 MB |
| FR-024 | Anonymous storage: 7-day expiry |
| FR-026 | Authenticated storage: null expiry |
| SC-003 | Refinement time: <60 seconds (tracked in `generation_time_seconds`) |
| SC-005 | File size: <5 MB (validated in model entity) |
| SC-008 | Physics time: <5 seconds (state transition timing) |

---

## Next Steps

1. Implement PostgreSQL schema from this model
2. Create SQLAlchemy models (Python) or Prisma schema (TypeScript)
3. Write migration scripts for schema evolution
4. Generate API contracts that operate on these entities (see `/contracts/`)
