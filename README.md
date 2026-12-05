# NullStudio

An offline-first collaborative canvas and runnable workflow studio built with **TypeScript**, **HTML5 Canvas 2D (`SpatialGrid`)**, **Yjs CRDTs**, and **Node.js WebSocket persistence**.

[![CRDT Acceptance Tests](https://img.shields.io/badge/CRDT%20Tests-7%2F7%20Passed-brightgreen)](tests/crdt/acceptance.test.js)
[![Feature Tests](https://img.shields.io/badge/Feature%20Tests-6%2F6%20Passed-brightgreen)](tests/features_test.js)
[![Scale Benchmark](https://img.shields.io/badge/10%2C000%20Objects-0.10ms%20Query-blue)](tests/benchmark_scale.js)
[![PWA](https://img.shields.io/badge/PWA-Offline%20Ready-informational)](manifest.json)

---

## Main Features

### 1. Live & Offline CRDTs
- **Yjs as One Source of Truth**: Every client converges to the same state via the `y-websocket` relay, optional `y-webrtc` peer-to-peer transport, and `y-indexeddb` browser storage.
- **Text Merging Down to the Letter**: When two people type in the same note at once, edits blend character-by-character using `Y.Text`.
- **Undo / Redo That Stays Yours**: `Ctrl+Z` and `Ctrl+Y` roll back or replay only your own local changes (`LOCAL_ORIGIN`) while leaving peer work untouched.
- **Conflict Badges You Can Click**: When scalar values clash (`x`, `y`, `width`, `height`, `color`), you see which value won and which lost—one click restores the alternative.
- **Working Together & Testing It**: Live peer cursors, object-level comment threads, capped voting rounds with ranked results, task assignments, dual-client view (`Alice` & `Bob`), and a 1,000-worker concurrency simulation.

### 2. Visual Workflow Automation (DAG Engine)
- **Runs in Order**: Connected canvas nodes execute in topological order using Kahn's algorithm, with built-in cycle detection.
- **Dry-Run vs. Live HTTP**: Dry-run checks graph order and payloads locally; live mode dispatches real HTTP/webhook steps.
- **Chaos Mode & Dead-Letter Queue (DLQ)**: Inject failures to test error handling, inspect failed payloads, and replay steps from the DLQ drawer.
- **Build Workflows With Plain Words**: Type a prompt to generate a connected multi-step pipeline directly on the canvas.

### 3. Canvas Synthesis (Local-First)
- **Board Summarizer**: Generates key points, decisions, action items, risks, and next steps, with Markdown export.
- **Mind Map Generator**: Builds radial mind maps and automatically places connectors.
- **Semantic Clustering & Duplicate Detection**: Groups related notes by word similarity and flags near-duplicates so you can merge them safely.
- **Task Extraction**: Converts board notes into assignable Kanban tasks after review.

### 4. Diagramming, Templates & Export
- **Canvas Tools**: Marquee multi-select, align and distribute, 8-point resize, rotation, snap-to-grid, smart alignment guides, and straight / elbow / curved connectors.
- **13 Built-In Templates**: Brainstorming, SWOT, Business Model Canvas, Kanban, User Journey, Mind Map, Decision Flowchart, System Architecture, Roadmap, Sprint Planning, Incident Response, Onboarding, and Payment Flow.
- **Presentation Mode**: Fullscreen slides with camera transitions, a slide counter, and speaker notes.
- **6 Export Formats**: High-Res PNG, Vector SVG, Printable PDF, Markdown Notes, Schema v2 JSON (with import), and Tasks CSV.

### 5. Spatial Rendering & Server Persistence
- **2D Spatial Grid**: Viewport frustum culling (`SpatialGrid`) paired with a dot grid, radar minimap, and a live telemetry HUD (frame rate, frame time, total/visible/culled counts).
- **Durable Server Backups**: Append-only `.bin` update journals with snapshot compaction in `./data/backups/`, plus query-token RBAC (`editor` vs. `viewer`).

---

## Quick Start

### Prerequisites
- **Node.js** v18+
- **npm** v9+

### 1. Install
```bash
git clone https://github.com/Krishnacymk/nullstudio.git
cd nullstudio
npm install
```

### 2. Configure Environment (Optional)
```bash
cp .env.example .env
# Optional: set GEMINI_API_KEY, PORT, DATA_DIR, or webhook URLs
```

### 3. Run Locally
```bash
# Development client (Vite, http://localhost:5173)
npm run dev

# Build production bundle and start the WebSocket relay + app server (http://localhost:3000)
npm run build
npm run start
```

---

## Automated Tests & Benchmarks

```bash
# CRDT 7-case acceptance suite
npm test

# Feature & integration suite (6 cases)
npm run test:features

# 10,000-object grid & CRDT benchmark
npm run test:scale

# Additional suites
npm run test:fuzz
npm run test:load
npm run test:1000

# Run full test suite
npm run test:all
```

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `V` | Select & marquee tool |
| `N` | Sticky note |
| `R` | Box / rectangle |
| `C` | Circle |
| `T` | Text |
| `L` | Connector arrow |
| `F` | Presentation slide frame |
| `H` / `Space + Drag` | Pan camera |
| `0` | Fit content to screen |
| `Wheel` | Zoom in / out |
| `Ctrl+Z` / `Cmd+Z` | Isolated undo |
| `Ctrl+Y` / `Cmd+Y` | Redo |
| `Ctrl+D` / `Cmd+D` | Duplicate selected |
| `Ctrl+G` / `Ctrl+Shift+G` | Group / ungroup selected |
| `Ctrl+A` / `Cmd+A` | Select all |
| `Delete` / `Backspace` | Delete selected |
| `Escape` | Clear selection / exit presentation |

---

## Scale Benchmark (`npm run test:scale`)

Measured locally via `node tests/benchmark_scale.js`:

| Object Count | CRDT Insertion | Viewport Query Time | Serialized Update Size |
| :--- | :--- | :--- | :--- |
| **500** | 24 ms | 0.273 ms | 102.4 KB |
| **1,000** | 30 ms | 0.139 ms | 206.5 KB |
| **5,000** | 133 ms | 0.080 ms | 1,080.6 KB |
| **10,000** | 183 ms | **0.099 ms** | 2,177.6 KB |
