# Iron Line — 8-Layer Pipeline

Data flows bottom-up (L0→L7) and loops back (L7→L0) in a 24ms cortical round-trip.

## The Stack

```
L7 ─ Security / Persona ──── history, search, qa                 5ms persona
L6 ─ Research / Medical ──── qbit-medical, freya, research-lab    5ms DICOM
L5 ─ RNDR + Data ──────────  qbit-studio, archflow, hexcast     16ms frame
L4 ─ Notepad / Everything ── quantum-notepad, kbatch              2ms classify
L3 ─ Quantum Terminal ─────  quantum-gutter, jawta, uvqbit       50μs classify
L2 ─ Commander (AI Race) ─── terminal commands, agent dispatch  100ms AI
L1 ─ Terminal + Search ───── qbit-search, HexTerm               100μs local
L0 ─ Super Speed ──────────  qbit-raw, steno-term/pad, μgrad    1.3ms boot
```

## Cortical Loop (24ms target)

```
Neuralink (1024 electrodes, BLE 2ms)
  → L7 Persona (steno_cortical 20μs)
  → L3 Quantum (intent → QASM 0.1μs)
  → L6 Medical (body system map, IK rig 1.5ms)
  → L5 RNDR (WebGL/Metal 16ms)
  → Device (display + camera capture)
  → L0 Ingest (steno_init 15μs)
  → Neuralink (return with steno-encoded routing history)

Total local: ~7.8ms | With HTTP: ~278ms
Steno overhead: 72μs = 0.3% of budget
```

## Layer Budget

| Layer | Budget | Apps |
|-------|--------|------|
| L0 | 1.3ms boot, 18ns/record | qbit-raw v1-v4, steno-term, steno-pad, μgrad |
| L1 | 100μs local, 270ms HTTP | qbit-search, terminal (HexTerm) |
| L2 | 100ms AI, 1ms corpus | Terminal commands, agent dispatch, corpus |
| L3 | 0.1μs gate, 50μs classify | quantum-gutter, jawta-audio, uvqbit |
| L4 | 2ms classify, 50μs prefix/line | quantum-notepad, kbatch |
| L5 | 16ms frame (60fps) | qbit-studio, archflow, hexcast |
| L6 | 5ms DICOM, 500μs IK | qbit-medical, freya, research-lab |
| L7 | 5ms persona resolve | history, search, qa |

## BroadcastChannel Bus (19 channels)

| Channel | Purpose |
|---------|---------|
| `hexterm` | General cross-app messaging, keystrokes, biometric |
| `iron-line` | Pipeline telemetry, layer→layer data flow |
| `quantum-prefixes` | Prefix state sync across all 49 apps |
| `qbit-dac` | DAC stats sync (5s interval) |
| `qbit-preflight` | Preflight verdict broadcast |
| `plan-corpus` | Plan corpus index distribution |
| `kbatch-training` | Training + biometric data |
| `quantum-loopback` | Contrail/spin chain/financial signals |
| `kbatch-transcript` | DCA transcript blocks |
| `hexcast-stream` | Video frame broadcast |
| `history-search` | Search engine ready/sync |
| `bloch-state` | Bloch sphere angles for multi-app viz |
| `ugrad-training` | Background generation training |
| `hexstream-chat` | Hex stream chat messaging |
| `hexterm-training` | HexTerm training data relay |
| `qbit-search` | Search query/result sync |
| `qbit-search-mesh` | Distributed search mesh coordination |
| `qp-theme` | Theme preference sync across apps |
| `sphere-vegas` | Bloch sphere Vegas-mode animation sync |

## Speed at Each Layer

| Layer | Classification | Engine |
|-------|---------------|--------|
| L0 | 3.2 ns/line | T5-native (Rust binary) |
| L1-L2 | 246 ns/line | JS regex (browser) |
| L3 | 246 ns/line | JS + WASM hybrid |
| L4-L7 | 246 ns/line | JS regex (browser) |
| MCP/hooks | 3.2 ns/line or 246 ns/line | T5 when available, JS fallback |
