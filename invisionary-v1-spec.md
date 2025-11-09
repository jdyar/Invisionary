# Invisionary — v1 Implementation Spec

> Voice-to-3D “genie”: speak an idea → see a rough 3D object that progressively refines into a CAD-like model, with basic physics, and a WebXR preview that will run on Quest.

---

## 0) Scope (v1)

- **Input:** non-engineer speech → natural language (NL) text.
- **Output:** progressively refined 3D artifact:
  - **Pass A:** coarse “block-out” mesh (primitives, proportions).
  - **Pass B:** parametric constraints (sizes, relationships) → cleaner mesh/sketch.
  - **Pass C:** materials + simple joints; rigid-body physics preview.
  - **Export:** glTF 2.0 (`.glb`) with KTX2 textures + Draco mesh compression for web/XR; optional USD/USDZ for DCC interop.
- **Viewers:** Web viewer ([three.js](https://threejs.org/)) with WebXR support; Quest loads via the native browser.
- **Non-goals (v1):** high‑fidelity FEA/CFD, full CAD history/constraints parity, rocket‑grade fluid dynamics; VR authoring UI (view‑only in VR).

---

## 1) Architecture (high level)

```
Speech → ASR → NL→DSL Planner → Modeler (Blender) → Physics (Blender)
        ↘ Live Preview State / LODs → Asset Export (glTF/USD) → WebXR Viewer (Quest)
```

- **ASR:** [faster‑whisper](https://github.com/SYSTRAN/faster-whisper) (CTranslate2).
- **Planner:** LLM converts NL → _ImagineScript_ (JSON DSL) with parameters, constraints, and refinement todo‑list.
- **Modeler:** Blender in headless mode (`--background`) via Python API (`bpy`). See [Blender Command Line](https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html) and [Blender Python API](https://docs.blender.org/api/current/index.html).
- **Physics:** Blender Rigid Body (Bullet). See [Rigid Body manual](https://docs.blender.org/manual/en/latest/physics/rigid_body/index.html).
- **Exporter:** glTF 2.0 (with [KTX2/BasisU](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_texture_basisu/README.md), [Draco](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_draco_mesh_compression/README.md), [material variants](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_materials_variants)); optional USD/USDZ ([OpenUSD](https://openusd.org/release/index.html)).
- **Viewer:** three.js ([GLTFLoader](https://threejs.org/docs/#examples/en/loaders/GLTFLoader), [KTX2Loader](https://threejs.org/docs/index.html?q=KTX2Loader), [DRACOLoader](https://threejs.org/docs/index.html?q=DRACOLoader)), WebXR ([VR setup](https://threejs.org/manual/en/how-to-create-vr-content.html), [WebXR API](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API)).
- **Progressive detail:** LODs ( [MSFT_lod](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Vendor/MSFT_lod/README.md) ) + material variants; USD variant sets ([Authoring Variants](https://openusd.org/docs/Authoring-Variants.html)).

---

## 2) Repos & Services

- `asr-svc/` — FastAPI + [faster‑whisper](https://github.com/SYSTRAN/faster-whisper); streams partial transcripts.
- `planner-svc/` — LLM routers (prompt → ImagineScript JSON).
- `blender-worker/` — Dockerized Blender CLI, runs Python ops; exposes job API. Headless rendering & exports. ([Blender CLI](https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html))
- `asset-pipeline/` — post‑processing ([gltfpack](https://github.com/zeux/meshoptimizer/blob/master/gltf/README.md)), storage (S3/MinIO).
- `web-viewer/` — Vite + three.js + WebXR; deployable static site.
- `schemas/` — JSON Schemas for ImagineScript.
- `ops/` — IaC, CI/CD, render farm configs.

---

## 3) Data Contracts

### 3.1 ImagineScript (JSON) — v0.1

```json
{
  "version": "0.1",
  "scene": { "units": "meter" },
  "objects": [
    {
      "id": "rocket_v1",
      "type": "assembly",
      "children": [
        {"id":"body","primitive":"cylinder","h":2.0,"r":0.25,"segments":48},
        {"id":"nose","primitive":"cone","h":0.4,"r":0.25},
        {"id":"fin_*","primitive":"box","w":0.02,"h":0.2,"d":0.1,"count":4,"radial":true}
      ],
      "constraints": [
        {"type":"align","a":"fin_*","b":"body","axis":"Z","offset":-0.8},
        {"type":"symmetry","targets":"fin_*","about":"Z","count":4}
      ],
      "materials":[{"target":"body","preset":"aluminum_brushed"}],
      "physics":{"mass":3.1,"center_of_mass":"auto","rigid":true}
    }
  ],
  "todos":[
    {"id":"T-001","title":"smooth nose fillet","priority":"med"},
    {"id":"T-002","title":"add engine bell detail","priority":"low"}
  ]
}
```

- **LLM output must validate** against this schema before modeling.
- Add `refinements[]` records to append subsequent detail passes.

### 3.2 Export Manifest

```json
{
  "glb_url": "s3://.../rocket_v1.glb",
  "variants": ["paint-red","paint-metal"],
  "lods": ["L0","L1","L2"],
  "usd_url": "s3://.../rocket_v1.usdz"
}
```

---

## 4) Component Specs (what to build)

### 4.1 ASR Service

- **Stack**: Python, FastAPI, [`faster-whisper`](https://github.com/SYSTRAN/faster-whisper) (`medium` or `large-v3` where GPU available).
- **Endpoints**: `POST /asr/stream` (websocket) → partial + final transcripts.
- **Notes**: Provide timestamps + sentence segmentation; VAD on. (Background: Whisper project: [openai/whisper](https://github.com/openai/whisper)).

### 4.2 Planner Service (NL → ImagineScript)

- **LLM prompts**: extract objects, dimensions (units→meters), constraints, materials, physics.
- **Validation**: JSON Schema check; on fail, return concise clarifying question (single turn).
- **Incremental**: accept `delta_nl` → produce `refinements[]`.

### 4.3 Blender Worker (Modeling & Physics)

- **Run mode**: Docker image of Blender; invoke with `--background --python main.py`. ([CLI args](https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html))
- **APIs**:
  - `POST /jobs/model` (payload: ImagineScript) → `.blend` + `.glb` + optional `.usd/z`.
  - `POST /jobs/physics` (payload: rigid body setup, simulation frames) → baked cache + preview.
- **Implementation**:
  - Use **bpy** API to create primitives, modifiers, parenting; **Geometry Nodes** for patterned instancing (e.g., radial fins). ([Geometry Nodes manual](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/index.html))
  - Store parameters as **custom properties** on objects (`bpy.props`). ([Python API](https://docs.blender.org/api/current/index.html))
  - Rigid bodies: Blender’s Bullet wrapper. ([Rigid Body](https://docs.blender.org/manual/en/latest/physics/rigid_body/index.html))
  - Optional **USD export** using `bpy.ops.wm.usd_export`. ([StackOverflow note](https://blender.stackexchange.com/questions/173240/is-it-possible-to-export-as-usd-using-python))

### 4.4 Export Pipeline

- **glTF**: enable **KTX2** textures ([KHR_texture_basisu](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_texture_basisu/README.md), [KTX2 overview](https://www.khronos.org/ktx/)) + **Draco** geometry compression ([KHR_draco](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_draco_mesh_compression/README.md)).
- **Variants**: surface finishes via **KHR_materials_variants** ([spec](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_materials_variants/README.md)).
- **LODs**: generate L0/L1/L2; optionally embed **MSFT_lod** ([spec](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Vendor/MSFT_lod/README.md)).
- **Post**: run **gltfpack** ([README](https://github.com/zeux/meshoptimizer/blob/master/gltf/README.md), [site](https://meshoptimizer.org/gltf/)).
- **USD** (optional): export `.usd/.usdz` ([OpenUSD](https://openusd.org/release/index.html)); variant sets ([Authoring Variants](https://openusd.org/docs/Authoring-Variants.html)).

### 4.5 Web Viewer (three.js + WebXR)

- **Loaders**: `GLTFLoader`, `KTX2Loader`, `DRACOLoader` ([GLTFLoader docs](https://threejs.org/docs/#examples/en/loaders/GLTFLoader), [KTX2Loader docs](https://threejs.org/docs/index.html?q=KTX2Loader), [DRACOLoader docs](https://threejs.org/docs/index.html?q=DRACOLoader)).
- **WebXR**: add `VRButton`, enable XR; see three.js VR guide ([how‑to](https://threejs.org/manual/en/how-to-create-vr-content.html)) and MDN ([WebXR API](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API)).
- **Optional web physics**: [`cannon-es`](https://github.com/pmndrs/cannon-es) for simple stacks/drops (server remains source of truth).

### 4.6 Quest Path (later)

- **Stage 1**: WebXR runs in Quest Browser; see Meta’s tutorial ([WebXR First Steps](https://github.com/meta-quest/webxr-first-steps)). Use the Immersive Web Emulator for desktop testing ([GitHub](https://github.com/meta-quest/immersive-web-emulator/), [Chrome Web Store](https://chromewebstore.google.com/detail/immersive-web-emulator/cgffilbpcibhmcfbgggfhfolhkfbhmik)).
- **Stage 2**: (Optional native) Unity + OpenXR Meta; use glTF runtime loader (e.g., [glTFast](https://github.com/atteneder/glTFast)) and Meta Voice SDK (not needed for v1).

---

## 5) Progressive Detailing Strategy

- **Initial block‑out**: primitives + approximate dimensions → **L0** preview instantly.
- **Refinement passes**:
  - `refinements[].operation ∈ { fillet, bevel, boolean, array, curve-profile, subdivision, panel-cut }`
  - Prefer **Geometry Nodes** for parametric, reversible edits.
- **Runtime “progression” in viewer**:
  - LOD swap‑in with **MSFT_lod**.
  - Material choices via **KHR_materials_variants** (e.g., “paint‑red”, “metal‑brushed”).
- **USD variant sets** mirror these states for DCC round‑trips.

---

## 6) Detailed Milestones

### M0 — Bootstrap (1–2 weeks)
- Docker images for `asr-svc`, `planner-svc`, `blender-worker`.
- Blender headless “hello cube” job + `.glb` export; command templates documented.

### M1 — Speak → Block‑Out (2–3 weeks)
- ASR streaming endpoint; Planner emits ImagineScript v0.1.
- Blender: primitives, simple constraints, radial instancing via Geo Nodes.
- Export `.glb` with KTX2/Draco; three.js viewer loads & toggles variants.

### M2 — Constraints & Physics (2–3 weeks)
- Add common constraints (align, symmetry, equal, concentric).
- Rigid‑body setup & short sim; bake preview.
- Add LOD generation + gltfpack.

### M3 — WebXR/Quest Preview (1–2 weeks)
- WebXR: VRButton, controller rays/teleport; Quest smoke‑test.
- Perf budgets: draw calls, tris, texture sizes (document thresholds).

### M4 — USD/Variants (stretch)
- USD/USDZ export; variant sets; document importer caveats.

---

## 7) Dev Environment & Commands

- **Blender Headless**:
  - `blender -b -P main.py -- --job spec.json --out /out` (see [CLI args](https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html)).
- **GLTF optimization**:
  - `gltfpack -i in.glb -o out.glb -tc -cc -noq` ([gltfpack README](https://github.com/zeux/meshoptimizer/blob/master/gltf/README.md)).
- **WebXR local testing**:
  - Meta’s **Immersive Web Emulator** ([GitHub](https://github.com/meta-quest/immersive-web-emulator/), [Edge Add‑ons](https://microsoftedge.microsoft.com/addons/detail/immersive-web-emulator/hhlkbhldhffpeibcfggfndbkfohndamj), [Chrome Web Store](https://chromewebstore.google.com/detail/immersive-web-emulator/cgffilbpcibhmcfbgggfhfolhkfbhmik)).
  - Optional link launching on devices: [ManageXR guide](https://help.managexr.com/en/articles/8055020-launching-webxr-links-with-quest-devices).

---

## 8) Acceptance Criteria (v1)

- **AC1**: “Build a simple rocket about knee‑high with four fins” → within ~10s, web viewer shows **L0** block‑out; **L1** refined within ~60s.
- **AC2**: One click “Enable Physics” → rigid‑body drop works; parameters visible (mass, bounciness).
- **AC3**: Exported `.glb` ≤ 5 MB for the rocket sample (via KTX2+Draco+gltfpack) and loads quickly on Quest LAN.
- **AC4**: WebXR “Enter VR” works on Quest Browser; model interactable (scale/teleport).
- **AC5**: At least two **material variants** (e.g., “paint‑red”, “metal‑brushed”).

---

## 9) Modeling & Physics Details (Blender)

- **Geometry Nodes**: arrays, radial instancing, parametric profiles; favor non‑destructive stacks. ([manual](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/index.html))
- **Custom Props**: store ImagineScript IDs + params on objects (`bpy.props`). ([API](https://docs.blender.org/api/current/index.html))
- **Rigid Body**: convex hull on assembly parts; collision margin; bake ~120 frames. ([manual](https://docs.blender.org/manual/en/latest/physics/rigid_body/index.html))
- **Eevee** for previews (real‑time).

---

## 10) Web Viewer Details

- **Loaders** (three.js):  
  - [GLTFLoader docs](https://threejs.org/docs/#examples/en/loaders/GLTFLoader)  
  - [KTX2Loader docs](https://threejs.org/docs/index.html?q=KTX2Loader)  
  - [DRACOLoader docs](https://threejs.org/docs/index.html?q=DRACOLoader)  
- **WebXR**:  
  - [three.js VR setup](https://threejs.org/manual/en/how-to-create-vr-content.html)  
  - [MDN WebXR API](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API)  
- **Optional web physics**: [`cannon-es`](https://github.com/pmndrs/cannon-es) (see [docs](https://pmndrs.github.io/cannon-es/)).

---

## 11) Quest Notes

- **WebXR on Quest Browser** is supported; launching via [ManageXR guide](https://help.managexr.com/en/articles/8055020-launching-webxr-links-with-quest-devices) or bookmarks.
- **Desktop testing**: Meta’s [Immersive Web Emulator](https://github.com/meta-quest/immersive-web-emulator/).

---

## 12) References (key docs)

- Blender Python API: https://docs.blender.org/api/current/index.html  
- Blender CLI (background): https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html  
- Geometry Nodes manual: https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/index.html  
- Rigid Body manual: https://docs.blender.org/manual/en/latest/physics/rigid_body/index.html  
- Fluid (Mantaflow): https://docs.blender.org/manual/en/latest/physics/fluid/index.html  
- glTF exporter (Blender): https://docs.blender.org/manual/en/latest/addons/import_export/scene_gltf2.html  
- KHR_texture_basisu: https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_texture_basisu/README.md  
- KHR_draco_mesh_compression: https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_draco_mesh_compression/README.md  
- KHR_materials_variants: https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_materials_variants/README.md  
- MSFT_lod: https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Vendor/MSFT_lod/README.md  
- gltfpack (meshoptimizer): https://github.com/zeux/meshoptimizer/blob/master/gltf/README.md  
- three.js docs: https://threejs.org/docs/  
- three.js VR intro: https://threejs.org/manual/en/how-to-create-vr-content.html  
- WebXR API (MDN): https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API  
- WebXR First Steps (Meta): https://github.com/meta-quest/webxr-first-steps  
- Immersive Web Emulator: https://github.com/meta-quest/immersive-web-emulator/  
- OpenUSD home: https://openusd.org/release/index.html  
- USD Authoring Variants: https://openusd.org/docs/Authoring-Variants.html  
- cannon-es: https://github.com/pmndrs/cannon-es
