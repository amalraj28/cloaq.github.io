# Plan: CLIENT_ONLY — Fully Browser-Based CloaQ

## Context

The current CloaQ project requires Docker, Python, Node.js, and a multi-stage build to run. The goal is to create a fully client-side version that works by simply opening an HTML file — no server, no build tools, no dependencies beyond a CDN-loaded quantum simulation library. This follows the philosophy outlined at https://blog.anantshri.info/making-security-tools-accessible-why-i-chose-the-browser/ — zero setup, privacy by architecture, self-hostable, verifiable source.

## Deliverables

1. **`client_only_philosophy.md`** — documents the design philosophy (to be created first)
2. **`client_only/quantum-circuit.min.js`** — bundled library for offline use (~14MB)
3. **`client_only/index.html`** — single file containing all HTML, CSS, and JS

## Technical Approach

### Quantum Simulation Library

**`quantum-circuit` v0.9.236** bundled locally at `client_only/quantum-circuit.min.js` (downloaded from unpkg). No CDN dependency — works fully offline. This is the only viable browser quantum library. It provides:

- OpenQASM 2.0 parsing via `importQASM()`
- All 6 required gates: X, CX, SWAP, CCX, CSWAP, S
- State vector simulation with `run()` + `measureAll()`
- SVG circuit visualization via `exportSVG(true)`
- UMD bundle exposes global `QuantumCircuit` constructor

No alternatives (qiskit.js doesn't exist; jsqubits lacks QASM/SVG/gates).

### Multi-Shot Simulation Strategy

The library's `run()` does a single state-vector simulation. For N shots, we loop N times: clone circuit via `save()`/`load()`, run, read measurement bitstring, aggregate counts. Use async batching (50 shots per `setTimeout` tick) to avoid blocking the UI.

### Algorithms (Direct Ports from Python)

All algorithms are faithful ports from the Python backend:

| Source File | Function | Ported To |
|-------------|----------|-----------|
| `backend/app/domain/qcircuit.py` | `encrypt()` (lines 41-64) | JS `encrypt()` |
| `backend/app/domain/qcircuit.py` | `decrypt()` (lines 66-108) | JS `decryptBitstring()` |
| `backend/app/domain/encryption.py` | `encrypt_qc()` (lines 5-27) | JS `encryptCircuit()` |
| `backend/app/domain/encryption.py` | `decrypt_measurements()` (lines 30-37) | JS `decryptMeasurements()` |
| `backend/app/domain/simulation.py` | `get_measurements()` | JS `simulateShotsAsync()` |
| `backend/app/core/qasm_io.py` | `read_qasm_from_string()` | Delegated to `quantum-circuit.importQASM()` |
| `frontend/src/pages/Index.tsx` | Full UI flow | Vanilla HTML/JS DOM manipulation |
| `frontend/src/components/MeasurementChart.tsx` | Bar chart | Pure CSS + JS rendering |

Key format is identical: `"{gate_index}#{qubit1}|{qubit2}@..."` with gate indices `{0:X, 1:CX, 2:SWAP, 3:CCX, 4:CSWAP, 5:S}`. Gate names use lowercase for the JS library API.

### CSS Design

Port all design tokens from `frontend/src/index.css` as CSS custom properties (HSL values). Build utility classes for cards, glows, charts, layout. No Tailwind, no framework.

Key tokens: dark navy background (`hsl(220 25% 8%)`), cyan accents (`hsl(185 100% 55%)`), teal quantum theme (`hsl(174 71% 56%)`), glow effects via `box-shadow`.

### UI Sections

Identical flow to the React frontend:

1. **Header** — CloaQ logo (CSS-animated) + subtitle
2. **Direct Decryption** — paste measurements JSON + key, decrypt standalone
3. **Step Indicators** — 3 numbered circles with arrows
4. **Step 1: Input** — QASM textarea (pre-filled with default) or `.qasm` file upload + "Encrypt" button
5. **Step 2: Encryption Results** — original/encrypted measurements, key, circuit SVGs, bar charts, **"Download Encrypted QASM" button**, "Decrypt" button
6. **Step 3: Decryption Results** — encrypted/decrypted measurements, comparison charts, "Start New Circuit" button

## Implementation Steps

### Step 1: Create `client_only_philosophy.md`
- Document the philosophy from the blog post
- Explain how it applies to CloaQ specifically

### Step 2: Create `client_only/index.html` — HTML Structure
- Full semantic HTML skeleton with all sections
- IDs on all dynamic elements for JS targeting
- Offline fallback comment for CDN library

### Step 3: Embed CSS
- Port all design tokens as `:root` custom properties
- Card, button, textarea, chart, glow, layout classes
- Responsive breakpoints (single column mobile, 2-column desktop)
- Toast notifications, step indicators

### Step 4: Embed JS — Core Infrastructure
- State object mirroring React state from `Index.tsx`
- `updateUI()` DOM sync function
- Toast notification system
- File upload handler, tab switching

### Step 5: Embed JS — Quantum Engine
- `parseQASM()` — wrap `QuantumCircuit.importQASM()`
- `simulateShotsAsync()` — N-shot async simulation with progress
- `getBitstring()` — extract measurement from circuit

### Step 6: Embed JS — Encryption/Decryption
- Port `encrypt()` from `qcircuit.py:41-64` — random gate selection, key generation
- Port `encryptCircuit()` from `encryption.py:5-27` — strip measurements, encrypt, restore
- Port `decryptBitstring()` from `qcircuit.py:66-108` — LIFO gate reversal
- Port `decryptMeasurements()` from `encryption.py:30-37` — count aggregation

### Step 7: Embed JS — Visualization & Export
- Circuit SVG rendering via `exportSVG(true)` into containers
- Bar chart rendering (pure CSS flex layout, proportional heights)
- **Download encrypted QASM file** — use `circuit.exportQASM()` to generate QASM string, trigger browser download via `Blob` + `URL.createObjectURL` + invisible `<a>` click
- Copy-to-clipboard buttons
- "Start New Circuit" reset

### Step 8: Polish
- Loading spinners during simulation
- Progress indicator for multi-shot simulation
- Cross-browser testing
- Download quantum-circuit.min.js from unpkg into client_only/

## Critical Source Files

- `backend/app/domain/qcircuit.py` — encrypt/decrypt algorithms (must port exactly)
- `backend/app/domain/encryption.py` — encrypt_qc and decrypt_measurements logic
- `backend/app/domain/simulation.py` — simulation flow
- `frontend/src/pages/Index.tsx` — complete UI structure and state management
- `frontend/src/components/MeasurementChart.tsx` — chart rendering logic
- `frontend/src/index.css` — all design tokens and theme colors
- `frontend/src/exports/exports.ts` — default QASM template string

## Verification

1. Open `client_only/index.html` directly in browser (no server needed)
2. Default QASM should be pre-filled in textarea
3. Click "Encrypt Circuit" — should show original vs encrypted measurements, circuit diagrams, and key
4. Click "Decrypt Circuit" — decrypted results should match original measurements
5. Copy key and encrypted measurements, scroll to top, paste into Direct Decryption — should produce same decrypted results
6. Upload a `.qasm` file via the file upload tab — should work identically
7. Verify no network requests at all (library is bundled locally)
8. Test "Start New Circuit" resets everything
9. Test "Download Encrypted QASM" — should download a valid .qasm file that can be re-imported
10. Test on Chrome, Firefox, Safari
