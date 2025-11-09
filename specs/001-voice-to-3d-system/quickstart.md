# Developer Quickstart Guide

**Feature**: Voice-to-3D Progressive Modeling System
**Date**: 2025-11-07
**For**: New developers joining the project

## Overview

This guide gets you from zero to running the full voice-to-3D system locally in ~30 minutes. By the end, you'll be able to:

- Speak a 3D object description into your browser
- See a 3D block-out model generated within 10 seconds
- Apply refinements and physics simulations
- View the model in WebXR on a Quest headset (optional)

---

## Prerequisites

### Required Software

- **Docker** 20.10+ and Docker Compose 2.0+
- **Node.js** 18+ and npm 9+
- **Python** 3.11+ and pip 23+
- **Git** 2.30+

### Optional (for local development without Docker)

- **PostgreSQL** 15+
- **MinIO** (S3-compatible storage)
- **Blender** 4.0+ (for 3D generation service)

### Hardware Recommendations

- **Minimum**: 8 GB RAM, 20 GB disk, dual-core CPU
- **Recommended**: 16 GB RAM, 50 GB disk, quad-core CPU, GPU (for faster-whisper)
- **VR Testing**: Meta Quest 2/3 on same network as development machine

---

## Quick Start (Docker Compose)

### 1. Clone Repository

```bash
git clone https://github.com/your-org/invisionary.git
cd invisionary
git checkout 001-voice-to-3d-system
```

### 2. Environment Setup

Copy example environment file:

```bash
cp .env.example .env
```

Edit `.env` and configure:

```bash
# Database
POSTGRES_USER=invisionary
POSTGRES_PASSWORD=dev_password_change_in_production
POSTGRES_DB=invisionary_dev

# S3 Storage
MINIO_ROOT_USER=minio_admin
MINIO_ROOT_PASSWORD=minio_secret
S3_BUCKET=invisionary-models

# LLM API (choose one)
OPENAI_API_KEY=sk-...
# OR
ANTHROPIC_API_KEY=sk-ant-...

# JWT Secrets
JWT_SECRET=generate_random_secret_here
JWT_ALGORITHM=HS256

# OAuth (optional, for accounts)
GOOGLE_CLIENT_ID=your-client-id
GOOGLE_CLIENT_SECRET=your-secret

# Service Ports
ASR_SERVICE_PORT=8001
PLANNER_SERVICE_PORT=8002
MODELING_SERVICE_PORT=8003
STORAGE_SERVICE_PORT=8004
WEB_VIEWER_PORT=3000
```

### 3. Start Services

```bash
docker-compose up -d
```

**What this starts**:
- PostgreSQL database (port 5432)
- MinIO object storage (port 9000, console 9001)
- ASR service (port 8001)
- Planner service (port 8002)
- Modeling service (port 8003)
- Storage service (port 8004)
- Web viewer frontend (port 3000)

**First start**: Services will download Docker images (~5 GB) and initialize databases (~2 minutes).

### 4. Verify Services

Check all services are healthy:

```bash
docker-compose ps
```

All services should show `Up` and `healthy` status.

Test API endpoints:

```bash
# Health checks
curl http://localhost:8001/health  # ASR
curl http://localhost:8002/health  # Planner
curl http://localhost:8003/health  # Modeling
curl http://localhost:8004/health  # Storage
```

All should return `{"status": "healthy"}`.

### 5. Open Web Viewer

Navigate to `http://localhost:3000` in your browser.

**First-time setup**:
1. Allow microphone access when prompted
2. You'll be assigned an anonymous session (7-day storage)
3. Optionally create an account for permanent storage

### 6. Create Your First Model

1. Click the microphone button
2. Speak: *"Create a rocket about two feet tall with four fins"*
3. Wait ~8 seconds for block-out model to appear
4. Click "Refine" → speak refinement: *"Make the nose cone smoother"*
5. Wait ~45 seconds for refined model
6. Click "Enable Physics" to see it drop and bounce

### 7. View in WebXR (Optional)

**On Meta Quest**:
1. Ensure Quest is on same WiFi as dev machine
2. Open Quest browser
3. Navigate to `http://<your-machine-ip>:3000`
4. Click "Enter VR" button
5. View model in 3D space

**Desktop testing**:
- Install [Immersive Web Emulator](https://chrome.google.com/webstore/detail/immersive-web-emulator/cgffilbpcibhmcfbgggfhfolhkfbhmik) Chrome extension
- Click extension icon → "Enter VR"

---

## Development Workflow

### Running Services Individually

**ASR Service** (speech recognition):
```bash
cd services/asr-service
python -m venv venv
source venv/bin/activate  # or `venv\Scripts\activate` on Windows
pip install -r requirements.txt
uvicorn src.api.main:app --reload --port 8001
```

**Planner Service** (NL → 3D):
```bash
cd services/planner-service
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn src.api.main:app --reload --port 8002
```

**Modeling Service** (3D generation):
```bash
cd services/modeling-service
# Requires Blender 4.0+ installed and in PATH
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn src.api.main:app --reload --port 8003
```

**Storage Service** (accounts, persistence):
```bash
cd services/storage-service
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
# Run migrations first
alembic upgrade head
uvicorn src.api.main:app --reload --port 8004
```

**Web Viewer** (frontend):
```bash
cd web-viewer
npm install
npm run dev  # Starts on port 3000
```

### Running Tests

**Unit tests** (each service):
```bash
cd services/asr-service  # or any service
pytest tests/unit -v
```

**Integration tests**:
```bash
cd services/planner-service
pytest tests/integration -v --docker  # Starts test containers
```

**Contract tests** (verify API specs):
```bash
cd services/planner-service
pytest tests/contract -v
```

**E2E tests** (full user flows):
```bash
cd web-viewer
npm run test:e2e  # Uses Playwright
```

### Debugging

**View logs**:
```bash
docker-compose logs -f asr-service      # ASR logs
docker-compose logs -f planner-service  # Planner logs
docker-compose logs -f modeling-service # Modeling logs
```

**Attach debugger** (Python services):
Add to `docker-compose.override.yml`:
```yaml
services:
  planner-service:
    command: python -m debugpy --listen 0.0.0.0:5678 --wait-for-client -m uvicorn src.api.main:app
    ports:
      - "5678:5678"  # Debugger port
```

Then attach your IDE debugger to `localhost:5678`.

**Inspect database**:
```bash
docker-compose exec postgres psql -U invisionary -d invisionary_dev
```

**Browse MinIO storage**:
Open `http://localhost:9001` (MinIO console)
- Login: `minio_admin` / `minio_secret`
- Browse bucket: `invisionary-models`

---

## Common Tasks

### Reset Database

```bash
docker-compose down -v  # Delete volumes
docker-compose up -d postgres storage-service  # Recreate
```

### Add Test Data

```bash
# Create sample models via API
cd scripts
python seed_test_data.py
```

### Update Dependencies

**Python services**:
```bash
cd services/planner-service
pip-compile requirements.in  # Updates requirements.txt
pip install -r requirements.txt
```

**Frontend**:
```bash
cd web-viewer
npm update
```

### Run Performance Benchmarks

```bash
cd tests/performance
pytest benchmark_generation.py -v
```

Expected results (on recommended hardware):
- Block-out generation: <10 seconds (SC-002)
- Refinement pass: <60 seconds (SC-003)
- Physics simulation: <5 seconds (SC-008)

---

## Architecture Overview

```
┌──────────────┐
│  Web Browser │  ← User speaks here
│  (Port 3000) │
└──────┬───────┘
       │ HTTP/WebSocket
       │
┌──────▼───────────────────────────────────────┐
│          API Gateway (future)                │
│        OR direct service calls (v1)          │
└──────┬───────────────────────────────────────┘
       │
       ├──→ ASR Service (8001)         ← faster-whisper
       │    - WebSocket streaming
       │    - Speech → text
       │
       ├──→ Planner Service (8002)     ← LLM API
       │    - NL → 3D parameters
       │    - Clarifying questions
       │
       ├──→ Modeling Service (8003)    ← Blender headless
       │    - Generate block-out
       │    - Apply refinements
       │    - Physics simulation
       │    - Export glTF
       │
       └──→ Storage Service (8004)     ← PostgreSQL + MinIO
            - User accounts
            - Model metadata
            - Session management
            - S3 file storage
```

---

## Troubleshooting

### "Service unhealthy" in docker-compose ps

**Check logs**:
```bash
docker-compose logs <service-name>
```

**Common issues**:
- Missing environment variables → check `.env`
- Database not ready → wait 30 seconds, restart service
- Out of memory → increase Docker memory limit (8GB+)

### Microphone not working

- **Chrome**: Check `chrome://settings/content/microphone`
- **Firefox**: Check permissions in address bar
- **HTTPS required**: Use `https://localhost:3000` or LAN IP (WebRTC security)

### Models not generating

1. **Check Blender**: `docker-compose exec modeling-service blender --version`
2. **Check LLM API**: Verify API key in `.env`, test: `curl https://api.openai.com/v1/models -H "Authorization: Bearer $OPENAI_API_KEY"`
3. **Check logs**: `docker-compose logs -f modeling-service`

### WebXR not working on Quest

- **Same network**: Quest and dev machine on same WiFi
- **Firewall**: Allow port 3000 inbound
- **HTTPS**: WebXR requires HTTPS (use `ngrok` or self-signed cert)

### Performance too slow

- **Enable GPU**: Update `docker-compose.yml` to use `nvidia-docker` for faster-whisper
- **Reduce quality**: Use `faster-whisper` medium model instead of large-v3
- **Optimize Blender**: Reduce geometry complexity in planner parameters

---

## Next Steps

1. **Read the docs**: See `specs/001-voice-to-3d-system/spec.md` for requirements
2. **Explore contracts**: See `specs/001-voice-to-3d-system/contracts/` for API specs
3. **Check tasks**: See `specs/001-voice-to-3d-system/tasks.md` for implementation roadmap (after `/speckit.tasks`)
4. **Join development**: Pick a task from `tasks.md` and create a feature branch

---

## Monitoring & Metrics

Access monitoring dashboards:

- **Grafana**: `http://localhost:3001` (metrics visualization)
- **Prometheus**: `http://localhost:9090` (metrics storage)
- **Sentry**: Configure in `.env` for error tracking

**Key metrics to watch**:
- Model generation latency (p95 <10s for block-out)
- Refinement latency (p95 <60s)
- Physics sim latency (p95 <5s)
- Concurrent users (max 50)
- Queue depth (should stay <10)

---

## Contributing

See `CONTRIBUTING.md` for:
- Code style guide (Black, ESLint, Prettier)
- Git workflow (feature branches, PR process)
- Testing requirements (80% coverage minimum)
- Documentation standards

**Quick PR checklist**:
- [ ] Tests added/updated and passing
- [ ] API contracts updated if schema changed
- [ ] Documentation updated
- [ ] No new linter warnings
- [ ] Performance benchmarks pass

---

## Getting Help

- **Slack**: #invisionary-dev channel
- **Issues**: GitHub issues for bug reports
- **Discussions**: GitHub discussions for questions
- **Wiki**: Project wiki for deep dives

**Office hours**: Tuesdays 2-3 PM PST (Zoom link in wiki)
