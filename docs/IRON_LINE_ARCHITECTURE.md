<!-- Synced from fornevercollective/uvspeed `.cursor/rules/iron-line-architecture.mdc` (body). Update via UPSTREAM.md. -->

# Iron Line Architecture — Full Pipeline

## 8-Layer Stack (L0–L7)

Every terminal and app in uvspeed maps to one or more Iron Line layers.
Data flows bottom-up (L0→L7) and loops back (L7→L0) in a 24ms cortical round-trip.

| Layer | Name | Apps | Budget |
|----|----|-----|-----|
| L0 | Super Speed Terminal | uterm, qbit-raw, qbit-steno-term, qbit-steno-pad, μgrad | 1.3ms boot, 18ns/record |
| L1 | Terminal + Search | iron-browser, qbit-search, terminal (HexTerm) | 100μs local, 270ms HTTP |
| L2 | Commander (AI Race) | terminal commands, agent dispatch, corpus | 100ms AI, 1ms corpus |
| L3 | Quantum Terminal | quantum-gutter, jawta-audio, uvqbit | 0.1μs gate, 50μs classify |
| L4 | Notepad / Everything | quantum-notepad, kbatch | 2ms classify, 50μs prefix/line |
| L5 | RNDR + Data | qbit-studio, archflow, hexcast | 16ms frame (60fps) |
| L6 | Research / Medical | qbit-medical, freya, research-lab | 5ms DICOM, 500μs IK |
| L7 | Security / Persona | history, search, qa | 5ms persona resolve |

## BroadcastChannel Bus

| Channel | Purpose | Used By |
|---|----|------|
| `hexterm` | General cross-app messaging, keystrokes, biometric | terminal, kbatch, jawta, feed, grid |
| `iron-line` | Pipeline telemetry, layer→layer data flow | qbit-search, μgrad, any L0–L7 aware app |
| `quantum-prefixes` | Prefix state sync (broadcastState/onStateChange) | All 38+ apps via quantum-prefixes.js |
| `plan-corpus` | Plan corpus index distribution | history, μgrad, plan-viewer |
| `kbatch-training` | Training + biometric data | kbatch → search/history |
| `quantum-loopback` | Contrail/spin chain/financial signals | kbatch → uvqbit |
| `kbatch-transcript` | DCA transcript blocks | kbatch → listeners |
| `hexcast-stream` | Video frame broadcast | hexcast, hexcast-send |
| `history-search` | Search engine ready/sync | search, history, extension |
| `bloch-state` | Bloch sphere angles for multi-app viz | uvqbit → listeners |

## Cortical Loop (24ms Round-Trip)

```
Neuralink (1024 electrodes, BLE 2ms)
  → L7 Persona (steno_cortical 20μs)
  → L3 Quantum (intent → QASM 0.1μs)
  → L6 Medical (body system map, IK rig 1.5ms, de-extinction)
  → L5 RNDR (WebGL/Metal 16ms)
  → Device (display + camera capture)
  → L0 Ingest (steno_init 15μs)
  → Neuralink (return with steno-encoded routing history)

Total local: ~7.8ms | With HTTP: ~278ms | Target: 24ms
Steno overhead: 72μs = 0.3% of budget
```

## R-Level Staircase (R0–R6)

| R | Name | Capability | Status |
|---|-----|-----|-----|
| R0 | micrograd | Scalar autograd, MLP, 19+59 datasets, curriculum, steno | BUILT |
| R1 | microtorch | Tensor class, Float32Array matmul, batched autograd | BUILT |
| R2 | minitorch | Adam optimizer, cross-entropy, real datasets | BUILT |
| R3 | μtorch | Embedding, LayerNorm, attention-ready ops | BUILT |
| R4 | μformer | Transformer blocks, MiniGPT, char generation | BUILT |
| R5 | μcortical | Cortical loop, Neuralink decode, real-time adaptation, 24ms | PLANNED |
| R6 | μorganoid | DNA parenthood cycle, organoid feedback, self-modifying code | PLANNED |

## R5: Cortical Loop

- Neuralink neural band decode (theta/alpha/gamma)
- steno_cortical: encode zone(3b) + band(2b) + confidence(4b) in whitespace
- Model adapts from cortical feedback in real-time
- 24ms round-trip with full optimization history in steno
- SensorBridge: Web Serial / BLE / Gamepad / keyboard / voice / camera adapters

## R6: DNA Parenthood Cycle (AI-to-DNA-to-Organoid-to-AI)

10-step biological feedback loop:
1. μgrad trains MLP → extracts weight pattern
2. Weights → steno-encode → DNA codon mapping (triplet code)
3. DNA sequence → synthetic biology lab (or simulation)
4. Grow organoid (cortical/cardiac/retinal) from encoded DNA
5. Stimulate organoid with input patterns
6. Record organoid electrical response
7. Response → steno-decode → extract learned adaptations
8. Adaptations → warm-start next μgrad generation
9. μgrad + organoid delta → new DNA encoding
10. GOTO 3 (organoid generations parallel digital generations)

### Where DNA Fits in Iron Line

- **L6 Medical (De-Extinction)**: 21 organisms × 8 revival targets, vibrational fingerprint
- **L3 Quantum**: VQC circuits encode weight patterns as rotation angles
- **L0 μgrad**: Generational learning IS digital DNA — weights persist via steno
- **Steno codec**: The encoding medium — DNA uses 4 bases (ACGT), steno uses 13 Unicode spaces

### Language-Agnostic Code DNA

μgrad's generational learning = code DNA:
- G1 cold start = random genome
- G2 warm start = inherited DNA (steno-decoded weights from G1)
- Gn = accumulated mutations (gradient updates) + selection pressure (loss improvement)
- Steno = the double helix — carries structural information invisibly

## Quantum Terminal Alignment

All terminal/qbit apps MUST include the quantum capability stack:
1. `quantum-prefixes.js` — 11 symbols, 59 languages
2. `qbit-dac.js` — DAC tracks, stripes, complexity, unified .qbit codec
3. `qbit-steno.js` — steganographic encoding (13 Unicode spaces, 19b/line)
4. `sw.js` — service worker registration
5. `// ===== QUANTUM PREFIX LIVE SYNC =====` init block
6. BroadcastChannel connectivity (at minimum `hexterm` + `quantum-prefixes`)

### Terminal-First Apps (lean quantum)

| App | Layer | Quantum Features |
|---|----|------|
| uterm | L0 | T5-native unified terminal, 40+ cmds, speed ladder, pipeline |
| qbit-raw | L0 | Raw speed terminal, steno benchmark |
| qbit-steno-term | L0 | Steno encode/decode terminal |
| qbit-steno-pad | L0 | Steno notepad |
| μgrad (ugrad-r0) | L0 | Autograd + VQC export + Bloch + QASM |
| qbit-search | L1 | Iron Line channel, 17 connectors |
| terminal (HexTerm) | L1-L2 | Commands, search, kbatch bridge |
| uvqbit | L3 | Full quantum viz, Bloch, circuits, QPU |
| qbit-studio | L5 | WebGL render, quantum effects |
| qbit-medical | L6 | DICOM, body systems, IK rig |

## Corpus → Capsule Cross-Reference

### Pipeline: corpus words → kbatch capsules → jawta analysis

1. **Plan corpus** (`plans/*.plan.md`) → `plan-corpus-indexer.js` → indexed categories
2. **Chat corpus** (`chat-corpus.json`) → session keywords, decision log
3. **kbatch capsules** (121 capsules, 16 categories): each has `words[]` array
4. **StenoEngine** in kbatch: `findConceptAcrossLanguages(atom)` maps atoms ↔ capsule words
5. **CapsuleAnalyzer**: keyboard ergonomics, contrail, rhythm, quantum prefix per word
6. **jawta-audio**: whisper transcript → `bridgeToKbatch()` → hexterm channel → kbatch

### Missing wiring (to add)

- `plan-corpus-indexer.js` in kbatch → feed plan words into capsule `words[]` arrays
- `BroadcastChannel('plan-corpus')` listener in kbatch for live corpus index updates
- kbatch terminal command: `kb capsule <id>` to drill a specific capsule from HexTerm
- jawta `bridgeToKbatch()` → include corpus terms in biometric context

## Gluelam Integration Points

```
quantum-prefixes.js  (59 langs, 11 symbols)
        ↓ requires
  qbit-dac.js        (tracks, stripes, complexity, .qbit codec)
        ↓ requires
  qbit-steno.js      (13 spaces, 19b/line, steganographic encoding)

Consumed by: 38+ HTML apps, μgrad, Cursor extension, MCP server,
             git hooks, build pipeline, CLI tools
```

## Speed Stack

```
Layer     Engine          Speed         Notes
build     pre-computed    0ns           steno already embedded at CI time
T5-native Rust byte-dispatch 3.2ns/line 312M lines/sec on M4 ★ NEW START
server    Rust standard   89.6ns/line   11.2M lines/sec on M4
browser   Rust→WASM       ~300ns/line   zero-install fast path
fallback  JS regex        ~246ns/line   works everywhere
```

T5-native (`t5.rs`, 623 lines): zero-alloc u16 2-byte dispatch + u32 I/O scan.
Matches FPGA projected speed (3ns) on consumer silicon. 76.6x faster than JS.
