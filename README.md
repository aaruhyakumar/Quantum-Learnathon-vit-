# Qualution Quantum Studio

**Live App:** [https://quantum-learnathon-nine.vercel.app/](https://quantum-learnathon-nine.vercel.app/)

Interactive, full-stack **Quantum Computing Workbench** combining a visual circuit composer, bidirectional Python/OpenQASM code sync, in-browser **Rust/WebAssembly** simulators, an IBM **Digital Twin** hardware noise & coupling studio (`FakeManilaV2`), **Gate Decomposition & Circuit Synthesis**, and **NVIDIA NIM-powered Circuit Optimization**.

---

## Key Capabilities

### 1. Visual Quantum Workbench & Bidirectional Code Sync
- **Interactive Circuit Composer (`CircuitCanvas`)**: Drag-and-drop single- and multi-qubit gates, interactive gate inspector (angle slider, π-fraction presets, control/target swap, 2-qubit drag retargeting), alignment modes (`Compact`, `Layers`, `Freeform`), Inspect mode, undo/redo history, and canvas wire controls.
- **3-View Live Synchronization**: Composer, **Code Editor** (Monaco with bidirectional Qiskit / PennyLane / Cirq / OpenQASM generation & parsing), and live **Statevector / Probabilities / Bloch Sphere / Q-Sphere / Phase Disk / MathBridge / Timeline** update interactively.
- **Workbench Ergonomics**: Light and Dark themes, File Workspace storage, Run Configuration modal, Command Palette, Keyboard Shortcuts overlay, and Voice command support.

### 2. Multi-Tier Hybrid Execution Router
Routes circuits automatically to the fastest exact simulator based on Clifford compatibility, qubit count, entanglement depth, and full-state visualization needs:

1. **Tier 1 — Local Rust/WASM (with TypeScript Fallback) Clifford Stabilizer**: Aaronson–Gottesman tableau simulator running in-browser for Clifford circuits.
2. **Tier 2 — Local Rust/WASM (with TypeScript Fallback) Statevector Engine**: Exact dense statevector, per-qubit reduced density Bloch coordinates, phase distributions, and amplitude inspection.
3. **Tier 3 — Qiskit Aer Matrix Product State (MPS)**: Backend tensor-network simulation (`/api/v1/simulate/mps`) for high-qubit, bounded-entanglement circuits with fidelity and truncation-error telemetry.
4. **Tier 4 — Cloud / QPU Interface**: Explicit roadmap stub (`cloudEngine.ts`) for workloads exceeding local classical simulation limits without fabricating results.

### 3. Hardware Topology & Digital Twin Suite
- **Coupling Topology & SWAP Routing (`DigitalTwinTopologyOverlay` & `TopologyModal`)**:
  - Built-in **IBM Falcon r5.4 (`FakeManilaV2`, 5Q)** physical bus overlay plus `Linear (5Q)`, `Cross (5Q)`, and `Heavy-Hex (16Q)` topologies.
  - Highlights direct physical links vs. non-adjacent 2-qubit gates requiring SWAP routing penalties directly from the canvas toolbar or **View → Hardware Topology & Digital Twin**.
- **Ideal vs. Calibrated Noisy Hardware Comparison (`DigitalTwinComparisonView`)**:
  - Compares noiseless ideal distributions against calibrated Qiskit Aer hardware noise models (`/api/v1/simulate/digital-twin`).
  - Displays classical state fidelity (computed via **Rust/WASM** `qualution_core` with TypeScript fallback), fidelity loss %, calibrated qubit `T₁`/`T₂`/frequency & `CX` gate error snapshots, and **AI Hardware Analysis** explanations (`digitalTwinTutor.ts`).
  - Operates seamlessly offline using verified `FakeManilaV2` calibration snapshots when the local Python backend is unavailable.

### 4. Optimization & Synthesis Studios
- **Circuit Optimization Studio**: Algebraic and depth/two-qubit-gate reduction via `/api/v1/circuits/optimize` and `/api/v1/ai/optimize` using **NVIDIA NIM** (`nvidia/nemotron-3.5-lightning-30b-a12b` configurable via `NVIDIA_API_KEY`) paired with exact equivalence verification (`correctness_verified`).
- **Gate Decomposition & Automated Circuit Synthesis**: Unroll circuits, synthesize arbitrary unitary matrices, or prepare target statevectors `|ψ⟩` into native basis sets (`ibm_eagle`, `euler_zyz`, `clifford_t`, `cirq_cz`) and OpenQASM with verified equivalence fidelity (`/api/v1/synthesis/*`).

---

## Repository Structure

```text
Quantum-Learnathon-vit-/
├── qualution-frontend/                 # React 19 + TypeScript + Vite 6 + Rust/WASM frontend
│   ├── src/
│   │   ├── api/                        # Backend REST clients (circuitApi, digitalTwinApi, optimization, synthesis)
│   │   ├── components/
│   │   │   ├── circuit/                # CircuitCanvas, DigitalTwinTopologyOverlay, DigitalTwinComparisonView
│   │   │   ├── code/                   # Monaco CodeEditor & framework sync
│   │   │   ├── layout/                 # Header, Sidebar, TopologyModal, CommandPalette, FileWorkspace
│   │   │   ├── optimization/           # OptimizationStudio modal
│   │   │   ├── synthesis/              # DecompositionSynthesisModal
│   │   │   └── visualization/          # StatevectorView, BlochSphere, QSphere, PhaseDisk, Timeline, MathBridge
│   │   ├── features/
│   │   │   ├── circuit/                # executionRouter, stabilizer/statevector/mps/digitalTwin engines & wasmManager
│   │   │   └── tutor/                  # Digital Twin physical noise explanation generator
│   │   └── wasm/qualution-core/        # Rust/wasm-pack core + prebuilt pkg/ binaries
│   └── vercel.json                     # Standalone frontend Vercel config
├── qualution-backend/                  # FastAPI + Qiskit Aer + NVIDIA NIM backend
│   ├── app/
│   │   ├── api/routes/                 # /ai, /circuits, /simulate, /synthesis, /backends, /benchmark, /health
│   │   ├── optimization/               # Multi-pass optimizer & unitary verifier
│   │   ├── schemas/                    # Pydantic request/response contracts (incl. Digital Twin)
│   │   └── services/                   # Aer Digital Twin service & NVIDIA NIM optimize service
│   └── tests/                          # Backend pytest suite
├── vercel.json                         # Root monorepo Vercel config
└── .env.example                        # Environment variable template
```

---

## Quick Start (Local Development)

### Prerequisites
- **Node.js** 20+ and **npm**
- **Python** 3.11+ (tested on Python 3.13)

### 1. Environment Setup
Copy `.env.example` as a reference and configure local environment variables:

```bash
# Backend (qualution-backend/.env)
NVIDIA_API_KEY=your-nvidia-api-key
NVIDIA_BASE_URL=https://integrate.api.nvidia.com/v1
NVIDIA_MODEL=nvidia/nemotron-3.5-lightning-30b-a12b
DATABASE_URL=sqlite:///./local_dev.db
SUPABASE_SERVICE_ROLE_KEY=local-dev-unused
INGESTION_SECRET=local-dev-unused
```

> **Security note:** Never commit `.env` files or API keys. `.env` and `*.env` are gitignored.

### 2. Install & Run the Backend (`http://127.0.0.1:8000`)

```bash
cd qualution-backend
pip install -r requirements.txt
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### 3. Install & Run the Frontend (`http://localhost:5173/Quantum-Learnathon-vit-/`)

```bash
cd qualution-frontend
npm ci
npm run dev -- --port 5173
```

---

## Backend API Endpoints (`/api/v1`)

| Domain | Endpoints |
| --- | --- |
| **Health** | `GET /api/v1/health`, `GET /api/v1/ready` |
| **Simulation** | `POST /api/v1/simulate`, `/statevector`, `/auto`, `/timeline`, `/mps`, `/digital-twin`, `/async`, `GET /job/{job_id}` |
| **Circuits & Optimization** | `POST /api/v1/circuits/validate`, `/convert/qiskit`, `/analyze`, `/metrics`, `/optimize`, `/run` |
| **NVIDIA AI Architect** | `POST /api/v1/ai/optimize` |
| **Synthesis & Decomposition** | `POST /api/v1/synthesis/decompose`, `/from-unitary`, `/from-state` |
| **Codegen & Codeparse** | `POST /api/v1/codegen/generate`, `/{framework}`, `POST /api/v1/codeparse/parse`, `/{framework}` |
| **Backends & Benchmarks** | `GET /api/v1/backends`, `POST /api/v1/benchmarks/run` |

---

## Verification & Testing

### Frontend Checks
```bash
cd qualution-frontend
npx tsc -p tsconfig.app.json --noEmit
npm run lint
npm run build:vercel
npm test
```

> Note: `mpsEngine.test.ts` includes live network round-trip tests against `http://127.0.0.1:8000/api/v1/simulate/mps`, so keep the FastAPI backend running when running the full Vitest suite.

### Backend Checks
```bash
cd qualution-backend
python -m pytest -q
```

---

## Deploying to Vercel

This repository is pre-configured for zero-Rust Vercel builds using the committed WASM package in `qualution-frontend/src/wasm/qualution-core/pkg/`:

1. Import **`aaruhyakumar/Quantum-Learnathon-vit-`** in Vercel (either with default Root Directory `.` using root [`vercel.json`](./vercel.json), or with Root Directory `qualution-frontend` using [`qualution-frontend/vercel.json`](./qualution-frontend/vercel.json)).
2. Build settings are automatically configured:
   - **Install Command:** `npm --prefix qualution-frontend ci` (root) or `npm ci` (subfolder)
   - **Build Command:** `npm --prefix qualution-frontend run build:vercel` (runs `vite build` with `base: '/'` when `VERCEL` is set)
   - **Output Directory:** `qualution-frontend/dist` (root) or `dist` (subfolder)
3. *(Optional)* Host `qualution-backend` on a Python service (Qiskit Aer exceeds Vercel's serverless bundle size limit) and set `VITE_API_BASE_URL` (`https://<your-backend>/api/v1`) and `VITE_BACKEND_URL` (`https://<your-backend>`) in Vercel Project Environment Variables. Client-side Stabilizer/Statevector WASM and offline `FakeManilaV2` Digital Twin mode continue working without a remote backend.
