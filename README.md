**NullStudio**

TypeScript, HTML5 Canvas 2D (`SpatialGrid`), Yjs CRDTs and Node.js WebSocket offering an offline first collaborative whiteboard and automation studio.

[![CRDT Tests](https://img.shields.io/badge/CRDT%20Tests-7%2F7%20Passed-brightgreen)](tests/crdt/acceptance.test.js) [![Features Tests](https://img.shields.io/bridge/Feature%20Tests-6%2F6%20Passed-brightgreen)](tests/features_test.js) [![Scalability](https://img.shields.io/badge/10%2C000%20Objects-0.10ms%20Query-blue)](tests/benchmark_scale.js) [![PWA](https://img.shields.io/badge/PWA-Offline%20Ready-informational)](manifest.json)
---
Key Capabilities

1. Realtime and Offline CRDTs
- Yjs Centralised Data Store: Clients synchronise through a ‘y-websocket’ central data transmission point. Optional additional data sharing includes y-webrtc for peer-to-peer, and y-indexeddb for browser local storage.
- Fine-grained Text Synchronisation: Simultaneous typing within a shared note causes clients to combine text changes one character at a time using Y.Text.
- Personalised Undo/Redo: Only your own edits may be undone/redone (LOCAL_ORIGIN). Peer edits are unaffected.
- Scalar Value Discrepancy Highlighting: Where two users specify differing scalar attributes (x, y, width, height and colour) the system shows which attribute was accepted and which rejected. Users may then toggle between these options.
- Collaborative Features & Evaluation: Live peer pointer indicators, per-object commenting functionality, limited voting and ranked outcomes, task allocation and a split-screen Alice/Bob interface. Additionally, a 1000-worker concurrency simulation is available.

2. Graphical Automation Engine (DAG)
- Topological Execution: Nodes are processed according to their topological sequence using Kahn’s algorithm. Cycles within graphs are also detected.
- Simulation and Live HTTP Operation: Graph sequencing and data can be analysed in simulation mode and executed in live mode to trigger actual HTTP/webhook actions.
- Simulation and Dead-Letter Drawer: Faults can be simulated to analyse error management. Failed data can be examined and re-executed using the dead-letter drawer.
- Natural Language Automation Design: Simply enter text to autonomously create and link together a multi-stage automation on the canvas.

3. Whiteboard Composition (Local-First)
- Whiteboard Summary: Highlights core ideas, decisions, tasks and potential issues. Export to Markdown is enabled.
- Mind Mapping: Radial mind-maps may be created and auto-linked.
- Semantics-based Grouping & Near-Duplicate Detection: Notes are organised thematically based on semantic likeness. Near-duplicates are recognised, allowing safe amalgamation.
- Kanban Task Creation: Post whiteboard review, notes can be transformed into Kanban style tasks for task allocation.

4. Graphics, Templates & Output
- Whiteboard Functionality: Multi-selection, object alignment and spacing, eight-way object resizing, rotation, grid snapping, intelligent alignment aids and straight, angled and curved linking.
- 13 Pre-designed Templates: Including brainstorming, SWOT, Business Model Canvas, Kanban, User Journey, Mind Map, Decision Flowchart, System Architecture, Roadmap, Sprint Planning, Incident Management, Onboarding and Payment Flow.
- Slideshow View: Enables full screen slideshow output including camera transition effects, a slide number indicator and presenter notes.
- Six Output Types: High-definition PNG, vector graphics (SVG), printable PDF, Markdown Notes, importable Schema v2 JSON and CSV tasks file.

5. Spatial Display and Server Storage
- 2D Spatial Grid: Combines frustum culling (SpatialGrid) with a dot lattice. Radar-style mini-map and real-time display of metrics such as frames per second, frame duration and totals/visible and culled object numbers are also provided.
- Persistent Back-up Data: An append-only .bin log of updates is maintained. Snapshot data compression is available. Server data is backed-up to ./data/backups/. Role Based Access Control (RBAC) is enabled (editor and viewer roles).
---
Getting Started
System Requirements

- Node.js 18+
- npm 9+

1. Installation
```bash
git clone https://github.com/Krishnacymk/nullstudio.git
cd nullstudio
npm install
```

2. Environment Setup (optional)
```bash
cp .env.example .env
# Optional: set GEMINI_API_KEY, PORT, DATA_DIR, or webhook URLs
```

3. Local Execution
```bash
# Development client (Vite, http://localhost:5173)
npm run dev

# Build production bundle and start the WebSocket relay + app server (http://localhost:3000)
npm run build
npm run start
```
---
Automated Testing and Evaluation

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

Shortcuts

Shortcut | Function
--- | ---
V | Select and marquee
N | Note
R | Box
C | Circle
T | Text
L | Arrow link
F | Slide frame
H / Spacebar + drag | Camera panning
0 | Auto-scale
Mouse wheel | Zoom
Ctrl+Z / Cmd+Z | Individual undo
Ctrl+Y / Cmd+Y | Redo
Ctrl+D / Cmd+D | Copy selected
Ctrl+G / Ctrl+Shift+G | Group/ungroup selected
Ctrl+A / Cmd+A | Select all
Delete / Backspace | Remove selected
Escape | Deselect and/or end slideshow
---

Scalability Evaluation (npm run test:scale)

Carried out locally using node tests/benchmark_scale.js:

Object Count | CRDT Addition Time | Viewport Query Duration | Update Data Size
--- | --- | --- | ---
500 | 24 ms | 0.273 ms | 102.4KB
1000 | 30 ms | 0.139 ms | 206.5KB
5000 | 133 ms | 0.080 ms | 1080.6KB
10000 | 183 ms | 0.099 ms | 2177.6KB
