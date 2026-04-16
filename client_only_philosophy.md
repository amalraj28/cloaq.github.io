# CloaQ Client-Only Philosophy

## Why Browser-Only?

This document captures the design philosophy behind the client-only version of CloaQ, inspired by [Making Security Tools Accessible: Why I Chose the Browser](https://blog.anantshri.info/making-security-tools-accessible-why-i-chose-the-browser/) by Anant Shrivastava.

---

## The Problem with the Current Setup

CloaQ's original architecture requires:

- **Docker** for containerization
- **Python 3.11** with Qiskit for quantum simulation
- **Node.js 20** for building the React frontend
- **Vite** as a build tool and dev server
- **npm** for frontend dependency management
- **pip** for Python dependency management
- **A multi-stage Docker build** to produce a production image

This is a robust production setup, but it creates a high barrier to entry. Someone who just wants to see how quantum circuit encryption works shouldn't need to install Docker, pull a 1GB+ image, or understand container orchestration.

> "We keep bringing bazookas to wrestling matches."

---

## Five Principles for Client-Only Tools

### 1. Zero Setup

No Docker. No Node. No Python. No build step. No terminal commands. Open `index.html` in any browser and it works. The browser is the only interface nearly everyone already has.

### 2. Privacy by Architecture

No backend means no data to breach. All quantum circuit simulation, encryption, and decryption happens entirely in the user's browser. No QASM input is ever sent to a server. No encryption keys are transmitted. No measurement results are stored anywhere.

> "If I never collect it, I don't have to protect it."

### 3. Self-Hostable and Offline-Capable

Download the `client_only/` folder, unzip, double-click `index.html`. Works on an airplane. Works behind a firewall. Works on a machine with no internet access (the quantum simulation library is bundled locally).

### 4. Verifiable Source

A single HTML file. No transpilation, no bundling, no minification of application code. Users can View Source, read every line, and verify exactly what the tool does. No hidden dependencies, no opaque build artifacts.

### 5. No Tracking, No Analytics, No Server

No cookies. No localStorage unless the user explicitly requests it. No API calls. No telemetry. The tool respects the user's privacy not by policy, but by architecture — there is simply no mechanism to collect data.

---

## How CloaQ Applies These Principles

### What Changed

| Aspect | Docker Version | Client-Only Version |
|--------|---------------|-------------------|
| Runtime | Docker container (800MB+) | Single HTML file + JS library |
| Quantum simulation | Qiskit (Python) | quantum-circuit (JavaScript) |
| Frontend | React + Vite + Tailwind | Vanilla HTML/CSS/JS |
| Server | FastAPI + Uvicorn | None |
| Build step | Multi-stage Dockerfile | None |
| Network requests | API calls to backend | None (library is bundled) |
| Deployment | Docker registry | Any static file host or local filesystem |

### What Stayed the Same

- The encryption algorithm (same gates, same key format)
- The decryption algorithm (same LIFO gate reversal)
- The encryption key format (`{gate_index}#{qubits}@...`)
- The 3-step user flow (Input → Encrypt → Decrypt)
- Direct decryption for restoring previous sessions
- Circuit visualization (improved: SVG instead of server-generated PNG)
- Measurement distribution charts
- The ability to upload `.qasm` files

### What Was Added

- **Download encrypted QASM** — export the obfuscated circuit as a `.qasm` file for use in other tools
- **Zero deployment** — works from the filesystem with no server at all

### Trade-offs Acknowledged

- **Performance**: JavaScript quantum simulation is slower than Qiskit's optimized C++ backend. For the small circuits (3-10 qubits) typical of CloaQ, this is acceptable.
- **Library size**: The `quantum-circuit` library is ~14MB. First load takes a moment. This is the price of offline capability.
- **Not for power users**: This is an on-ramp for understanding quantum circuit encryption, not a replacement for production-grade quantum computing frameworks.

---

## The Pocket Knife

> "You don't always need the bazooka. Sometimes, all it takes is a well-sharpened pocket knife."

The Docker-based CloaQ is the bazooka — full-featured, production-ready, and heavy. The client-only version is the pocket knife — lightweight, always available, and surprisingly capable for the job at hand.
