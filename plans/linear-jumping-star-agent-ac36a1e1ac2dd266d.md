# Plan: Browser-Based Quantum Circuit Simulation

## Research Findings

### Recommended Library: `quantum-circuit` (v0.9.236)

**Repository:** github.com/quantastica/quantum-circuit
**License:** MIT | **Size:** 14.4 MB unpacked | **Downloads:** ~117/week

This package meets all requirements for browser-based quantum circuit simulation. It is a pure JavaScript state vector simulator that runs entirely client-side with no Node.js dependency.

---

### CDN Availability

| CDN | URL | Status |
|-----|-----|--------|
| unpkg | `https://unpkg.com/quantum-circuit` | **Confirmed working** - UMD bundle exposes `QuantumCircuit` as a global |
| jsdelivr | `https://cdn.jsdelivr.net/npm/quantum-circuit` | Not confirmed (timeout during research), but should work given the package is on npm |

**Recommended usage:**
```html
<script type="text/javascript" src="https://unpkg.com/quantum-circuit"></script>
<script type="text/javascript">
    var circuit = new QuantumCircuit(3);
    // ... use circuit
</script>
```

---

### Gate Support (All 6 Required Gates Confirmed)

| Gate | Method Call | Qubits | Description |
|------|------------|--------|-------------|
| X | `circuit.appendGate("x", 0)` | 1 | Pauli X (NOT) |
| CX | `circuit.appendGate("cx", [0, 1])` | 2 | Controlled NOT (CNOT) |
| SWAP | `circuit.appendGate("swap", [0, 1])` | 2 | SWAP |
| CCX | `circuit.appendGate("ccx", [0, 1, 2])` | 3 | Toffoli (CCNOT) |
| CSWAP | `circuit.appendGate("cswap", [0, 1, 2])` | 3 | Controlled SWAP (Fredkin) |
| S | `circuit.appendGate("s", 0)` | 1 | Phase PI/2 over Z-axis |

Full gate set also includes: id, y, z, h, srn, srndg, r2, r4, r8, rx, ry, rz, u1, u2, u3, t, sdg, tdg, gpi, gpi2, vz, cy, cz, ch, csrn, srswap, iswap, xx, yy, zz, xy, ms, cr2, cr4, cr8, crx, cry, crz, cu1, cu2, cu3, cs, ct, csdg, ctdg, csrswap, reset, measure.

---

### Implementation Steps for Browser Workflow

#### Step 1: Parse QASM Input

```javascript
var circuit = new QuantumCircuit();
circuit.importQASM(qasmString, function(errors) {
    if (errors) {
        console.error("QASM parse errors:", errors);
    }
});
```

Also supports importing from: Qiskit, Cirq, Quil, IONQ, OpenQASM 2.0.

#### Step 2: Apply Quantum Gates

```javascript
var circuit = new QuantumCircuit(numQubits);

// Apply gates in sequence
circuit.appendGate("x", 0);              // X gate on qubit 0
circuit.appendGate("cx", [0, 1]);        // CNOT: control=0, target=1
circuit.appendGate("swap", [0, 1]);      // SWAP qubits 0 and 1
circuit.appendGate("ccx", [0, 1, 2]);    // Toffoli: controls=0,1 target=2
circuit.appendGate("cswap", [0, 1, 2]);  // Fredkin: control=0, swap 1,2
circuit.appendGate("s", 0);              // S gate on qubit 0
```

Custom gates can also be registered with `circuit.registerGate("customName", matrix)`.

#### Step 3: Simulate and Get Measurements

```javascript
// Run simulation
circuit.run();

// Get measurement results
var measurements = circuit.measureAll();    // Returns array of 0s and 1s
var singleBit = circuit.measure(0);         // Returns 0 or 1 for wire 0
var probs = circuit.probabilities();        // Probability array per qubit

// Classical registers
circuit.addMeasure(0, "c", 0);             // Measure wire 0 into classical reg "c" bit 0
var cregVal = circuit.getCregValue("c");   // Get classical register value

// State vector (sparse - only non-zero amplitudes)
var stateStr = circuit.stateAsString(true); // Only possible states

// Print full state for debugging
circuit.print();                            // Logs to console
```

#### Step 4: Generate Circuit Visualizations

```javascript
// Export as SVG (embedded style)
var svg = circuit.exportSVG(true);  // true = embedded SVG with styles
document.getElementById("circuit-container").innerHTML = svg;

// Also supports:
// circuit.exportQuil()      - Export to Quil
// circuit.exportQASM()      - Export to OpenQASM
// circuit.exportQiskit()    - Export to Qiskit Python
// circuit.exportCirq()      - Export to Cirq Python
// circuit.exportIONQ()      - Export to IONQ JSON
```

#### Step 5: Encrypt/Decrypt Using Gate Operations

The encryption/decryption workflow can leverage the reversible nature of quantum gates:

- **Encryption:** Apply a sequence of gates (X, CX, SWAP, CCX, CSWAP, S) to transform the quantum state
- **Decryption:** Apply the inverse gate sequence in reverse order to recover the original state
- **Key insight:** Most quantum gates are self-inverse (X, CX, SWAP, CCX, CSWAP) or have known inverses (S -> Sdg)

```javascript
// Example: Encrypt by applying gates
function encrypt(circuit, key) {
    // Apply gates based on key
    for (var i = 0; i < key.length; i++) {
        circuit.appendGate(key[i].gate, key[i].qubits);
    }
}

// Decrypt by applying inverse gates in reverse
function decrypt(circuit, key) {
    for (var i = key.length - 1; i >= 0; i--) {
        var inverseGate = getInverse(key[i].gate);
        circuit.appendGate(inverseGate, key[i].qubits);
    }
}
```

---

### Alternative Libraries (Evaluated)

| Library | Status | Verdict |
|---------|--------|---------|
| **qiskit.js** | Does not exist as an official browser library | Not viable - IBM Qiskit is Python-only |
| **jsqubits** | Exists (jsqubits) but less feature-rich | No QASM parsing, limited gates, no SVG visualization |
| **quantum-circuit** | Full-featured, browser-compatible | **Recommended** - meets all requirements |

No other pure-browser JavaScript quantum simulation library was found that matches the feature set of `quantum-circuit`.

---

### Integration into cloaq Project

To integrate into the existing codebase:

1. **Add CDN script tag** to the HTML entry point(s):
   ```html
   <script src="https://unpkg.com/quantum-circuit"></script>
   ```

2. **Create a quantum simulation module** (e.g., `src/utils/quantum-simulation.ts` or similar) that wraps the `QuantumCircuit` API for the project's specific encryption/decryption needs.

3. **Build the UI components** for:
   - QASM input editor
   - Circuit visualization display (SVG container)
   - Measurement results display
   - Encryption/decryption controls

4. **Wire up the workflow**: QASM input -> parse -> apply gates -> simulate -> display visualization + measurement results.

---

### Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Package size (14.4 MB) | Acceptable for browser if loaded via CDN with caching; consider lazy-loading |
| jsdelivr CDN not confirmed | Use unpkg (confirmed working); jsdelivr should also work given npm presence |
| No TypeScript types | Use `declare` or create a basic `.d.ts` file; or use via `window.QuantumCircuit` |
| Performance for large circuits | Package uses sparse state vector map - efficient for typical encryption circuits |
| Package maintenance | Last publish date should be checked; v0.9.236 suggests active development |

---

### Summary

The `quantum-circuit` npm package is the clear choice for browser-based quantum circuit simulation. It provides everything needed for the encryption/decryption workflow:

- **Browser-compatible** via UMD bundle on unpkg CDN
- **All 6 required gates** supported (X, CX, SWAP, CCX, CSWAP, S)
- **QASM parsing** via `importQASM()`
- **Full simulation** with measurement and state vector access
- **SVG visualization** via `exportSVG()`
- **No alternatives** come close in terms of feature completeness for browser use
