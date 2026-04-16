# CloaQ - Project Flow

## Overview

CloaQ is a quantum circuit encryption and visualization platform. It combines **quantum encryption (Q)** with **classical decryption (Cl)** to demonstrate quantum circuit obfuscation. Users input quantum circuits in QASM format, encrypt them with random quantum gates, simulate both versions, and decrypt measurement results using a generated key.

**Tech Stack:** FastAPI (Python 3.11) backend, React + Vite (TypeScript) frontend, Qiskit for quantum simulation, Docker for deployment.

---

## Architecture

```
Browser (React SPA)
    |
    | POST /api/encrypt, /api/decrypt, GET /api/image/{filename}
    v
FastAPI Backend (port 8000)
    |
    +-- app/api/          FastAPI route handlers
    +-- app/services/     Orchestration layer
    +-- app/domain/       Business logic (QCircuit, encryption, simulation, visualization)
    +-- app/core/         Utilities (QASM I/O, metrics, data structures)
    +-- app/models/       Pydantic request/response models
```

The application is **stateless** -- there is no database. All data flows through API request/response cycles. Circuit visualization images are stored temporarily on disk (`/tmp/cloaq/`) and served via a GET endpoint.

---

## Encryption Flow (Primary Path)

```
User enters QASM circuit (text or .qasm file upload)
    |
    v
POST /api/encrypt  { qasm_string, key_size: 20, shots: 1024 }
    |
    v
app/services/encryption.py :: encrypt_and_measure()
    |
    +-- 1. Parse QASM string into QuantumCircuit
    |       app/core/qasm_io.py :: read_qasm_from_string()
    |         Detects OpenQASM 2.0 or 3.0 header, parses with qiskit.qasm2/qasm3
    |       app/domain/qcircuit.py :: QCircuit.from_qasm_string()
    |
    +-- 2. Encrypt the circuit
    |       app/domain/encryption.py :: encrypt_qc()
    |         a. Deep-copy the circuit
    |         b. Remove existing measurement gates
    |         c. Track which qubits were measured
    |         d. QCircuit.encrypt(key_size) -- randomly applies quantum gates:
    |              Gate pool: X, CX, SWAP, CCX, CSWAP, S
    |              Randomly selects gates and target qubits until key_size is consumed
    |              Generates an encoded key string (format: "{gate_index}#{qubit1}|{qubit2}@...")
    |         e. Re-attach measurements to the previously-measured qubits
    |         f. Returns (encrypted_circuit, key_string)
    |
    +-- 3. Simulate both circuits
    |       app/domain/simulation.py :: get_measurements()
    |         Uses Qiskit AerSimulator to run shots (default 1024)
    |         Returns dict of {bitstring: count} for each circuit
    |
    +-- 4. Generate circuit diagram images
    |       app/domain/visualization.py :: get_image_url()
    |         Uses qiskit.visualization.circuit_drawer (matplotlib backend)
    |         Saves PNG to /tmp/cloaq/circuit_{uuid}.png
    |         Returns image URL path: /image/circuit_{uuid}.png
    |
    v
Response JSON:
{
    "original_results":   {"00": 512, "11": 512},
    "encrypted_results":  {"01": 487, "10": 537},
    "original_circuit":   "/image/circuit_abc123.png",
    "encrypted_circuit":  "/image/circuit_def456.png",
    "key":                "0#1|2@3#0|1|2@..."
}
    |
    v
Frontend displays: measurement charts, circuit image buttons, copyable key
```

---

## Decryption Flow

There are two decryption paths in the UI:

### Path A: In-session decryption (Step 2 -> Step 3)

After encryption, the user clicks "Decrypt Circuit". The encrypted measurements and key are sent from the encryption result directly.

```
POST /api/decrypt  { encrypted_values, key }
    |
    v
app/services/encryption.py :: decrypt_results()
    |
    v
app/domain/encryption.py :: decrypt_measurements()
    |
    +-- For each (bitstring, count) in encrypted_measurements:
    |     QCircuit.decrypt(key, bitstring)
    |       a. Parse key string into a deque of (gate_name, qubits)
    |       b. Process gates in reverse order (LIFO via custom Deque)
    |       c. For each gate, apply inverse operation to the bit array:
    |            X      -> XOR the bit
    |            CX     -> XOR target with control
    |            CCX    -> XOR target with (control1 AND control2)
    |            SWAP   -> swap two bits
    |            CSWAP  -> conditional swap based on control bit
    |            S      -> (phase gate, no classical inverse needed)
    |       d. Return corrected bitstring
    |     Aggregate counts by decrypted bitstring
    |
    v
Response JSON: { "decrypted_results": {"00": 512, "11": 512} }
```

### Path B: Direct decryption (top of page)

Users can paste encrypted measurements (JSON) and a key from a previous session to decrypt without re-encrypting. Same API endpoint, different UI entry point.

---

## Encryption Key Format

The key is a string encoding the sequence of quantum gates applied during encryption:

```
{gate_index}#{qubit1}|{qubit2}|...@{gate_index}#{qubit1}|...@...
```

- `gate_index` maps to a gate: `{0: X, 1: CX, 2: SWAP, 3: CCX, 4: CSWAP, 5: S}`
- Qubit indices are pipe-delimited after `#`
- Gate entries are separated by `@`
- Example: `1#0|1@0#3` = CX on qubits 0,1 followed by X on qubit 3

Decryption processes gates in reverse order (LIFO) to invert the encryption.

---

## Frontend Flow

**Single-page app** at `/` (`frontend/src/pages/Index.tsx`):

1. **Direct Decryption section** (always visible at top) -- paste measurements + key for standalone decryption
2. **Step 1: Input Circuit** -- QASM text editor (pre-filled with a Bell state example) or `.qasm` file upload
3. **Step 2: Encryption Results** -- shows after encryption: original vs encrypted measurements, circuit diagram buttons, bar charts, and a "Decrypt" button
4. **Step 3: Decryption Results** -- shows after decryption: encrypted vs decrypted measurements with comparison charts, and a "Start New Circuit" reset button

Step indicators (1-2-3) track progress. Each result section animates in when its data becomes available.

**Key components:**
- `MeasurementChart` -- custom bar chart for measurement distribution
- `ParticleBackground` -- animated canvas background
- `CloaQLogo` -- branding component
- `Dialog` -- modal for viewing full circuit diagram images

---

## API Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/health` | Health check (`{"status": "ok"}`) |
| POST | `/api/encrypt` | Encrypt circuit, simulate, return results + images + key |
| POST | `/api/decrypt` | Decrypt measurement results using key |
| GET | `/api/image/{filename}` | Serve circuit diagram PNG from temp storage |
| GET | `/` | Serve React SPA (production only) |
| GET | `/{path}` | SPA catch-all fallback (production only) |

---

## Request/Response Models

**POST /api/encrypt**
```json
// Request
{ "qasm_string": "OPENQASM 2.0; ...", "key_size": 20, "shots": 1024 }

// Response
{
    "original_results":   {"00": 512, "11": 512},
    "encrypted_results":  {"01": 487, "10": 537},
    "original_circuit":   "/image/circuit_xxx.png",
    "encrypted_circuit":  "/image/circuit_yyy.png",
    "key":                "..."
}
```

**POST /api/decrypt**
```json
// Request
{ "encrypted_values": {"01": 487, "10": 537}, "key": "..." }

// Response
{ "decrypted_results": {"00": 512, "11": 512} }
```

---

## Backend Module Map

```
backend/
  main.py                          FastAPI app, CORS, static file serving, route includes
  app/
    api/
      encryption.py                POST /encrypt, POST /decrypt handlers
      image.py                     GET /image/{filename} handler
    services/
      encryption.py                Orchestration: encrypt_and_measure(), decrypt_results()
    domain/
      qcircuit.py                  QCircuit class: QASM parsing, encrypt(), decrypt(),
                                    gate mappings, measurement helpers
      encryption.py                encrypt_qc() and decrypt_measurements() logic
      simulation.py                get_measurements() via Qiskit AerSimulator
      visualization.py             Circuit diagram PNG generation via matplotlib
    core/
      qasm_io.py                   OpenQASM 2.0/3.0 version detection and parsing
      dequeue.py                   Custom deque (used for LIFO gate processing in decrypt)
      metrics.py                   Performance metrics utilities
      utils.py                     UUID generation for image filenames
    models/
      request_models.py            Pydantic models: EncryptRequest, DecryptRequest
```

---

## Frontend Module Map

```
frontend/src/
  main.tsx                         React entry point
  pages/
    Index.tsx                      Main page: 3-step encrypt/decrypt workflow + direct decrypt
    NotFound.tsx                   404 fallback
  components/
    MeasurementChart.tsx           Bar chart for measurement results
    ParticleBackground.tsx         Animated particle canvas
    CloaQLogo.tsx                  Logo component
    ui/                            Radix UI primitives (Button, Card, Tabs, Dialog, Textarea, etc.)
  exports/
    exports.ts                     Default QASM template (Bell state circuit)
  hooks/                           Custom React hooks
  lib/                             Utility functions
```

---

## Development & Deployment

### Local Development

```bash
# Frontend (port 8080, proxies /api to backend)
cd frontend && npm run dev

# Backend (port 8000)
cd backend && uvicorn main:app --reload
```

Vite dev server proxies `/api` requests to `http://localhost:8000` (configured in `vite.config.ts`).

### Docker Deployment

Multi-stage Dockerfile:

1. **frontend-builder** (Node 20) -- `npm ci && npm run build` -- produces `frontend/dist/`
2. **deps-builder** (Python 3.11) -- `pip install -r requirements.txt` with build tools
3. **runtime** (Python 3.11-slim) -- copies site-packages, backend code, and frontend dist

```bash
docker compose up --build       # Builds and runs on port 8000
```

In production, FastAPI serves both the API and the built React static files from `frontend/dist/`. All traffic goes through port 8000.

### Cross-platform Build

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t cloaq/cloaq:latest --push .
```

---

## Data Flow Summary

```
QASM Input
    |
    v
[QASM Parser] -- detect v2/v3 --> [QCircuit wrapper]
    |
    +-- [Original] --> [AerSimulator] --> original measurements
    |                 [Circuit Drawer] --> original diagram PNG
    |
    +-- [Encrypt] --> apply random gates --> encrypted QCircuit + key string
                         |
                         +-- [AerSimulator] --> encrypted measurements
                         +-- [Circuit Drawer] --> encrypted diagram PNG
    |
    v
Results + Key returned to browser
    |
    +-- [Decrypt] --> reverse gates in LIFO order --> decrypted measurements
```
