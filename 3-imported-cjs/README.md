# `3-imported-cjs`

Imports `LOW_16` via `require('./low_16.cjs')` (CommonJS destructuring).

## Run

```bash
node benchmark.cjs
bun benchmark.cjs
```

Or regenerate everything from the repo root with `../run.sh`.

> Note: standalone `v8` and `spidermonkey` shells do not implement CommonJS `require()`, so this variant only runs in Node.js and Bun.

## Results — `linux-x64` (Intel Core i5-8350U, locked `1 GHz`, pinned to core `2`, `Checksum: f04cd0ad`)

| Runtime | Best | Median |
| :--- | ---: | ---: |
| [Node.js `18.20.8`](./results/linux-x64/node-18.20.8.txt) | `11.41 ns (87.62 M iter/s)` | `11.78 ns (84.92 M iter/s)` |
| [Node.js `24.24.0`](./results/linux-x64/node-24.24.0.txt) | `11.86 ns (84.34 M iter/s)` | `12.13 ns (82.42 M iter/s)` |
| [Node.js `26.15.1`](./results/linux-x64/node-26.15.1.txt) | `11.85 ns (84.38 M iter/s)` | `12.06 ns (82.91 M iter/s)` |
| [Bun `1.3.14`](./results/linux-x64/bun-1.3.14.txt) | `56.90 ns (17.57 M iter/s)` | `59.78 ns (16.73 M iter/s)` |
| [Bun `1.4.5`](./results/linux-x64/bun-1.4.5.txt) | `13.12 ns (76.25 M iter/s)` | `13.32 ns (75.06 M iter/s)` |
| [Bun `1.5.0`](./results/linux-x64/bun-1.5.0.txt) | `13.12 ns (76.24 M iter/s)` | `13.39 ns (74.67 M iter/s)` |

## Results — `darwin-arm64` (Apple M1 Pro, AC power, unpinned, `Checksum: f04cd0ad`)

| Runtime | Best | Median |
| :--- | ---: | ---: |
| [Node.js `18.20.8`](./results/darwin-arm64/node-18.20.8.txt) | `1.63 ns (614.06 M iter/s)` | `1.64 ns (610.62 M iter/s)` |
| [Node.js `24.22.3`](./results/darwin-arm64/node-24.22.3.txt) | `1.44 ns (692.08 M iter/s)` | `1.48 ns (674.01 M iter/s)` |
| [Node.js `24.24.0`](./results/darwin-arm64/node-24.24.0.txt) | `1.45 ns (690.97 M iter/s)` | `1.45 ns (689.62 M iter/s)` |
| [Node.js `26.15.1`](./results/darwin-arm64/node-26.15.1.txt) | `1.57 ns (638.54 M iter/s)` | `1.57 ns (638.04 M iter/s)` |
| [Bun `1.3.14`](./results/darwin-arm64/bun-1.3.14.txt) | `4.49 ns (222.61 M iter/s)` | `4.51 ns (221.93 M iter/s)` |
| [Bun `1.4.5`](./results/darwin-arm64/bun-1.4.5.txt) | `1.84 ns (543.87 M iter/s)` | `1.84 ns (542.24 M iter/s)` |
| [Bun `1.5.0`](./results/darwin-arm64/bun-1.5.0.txt) | `1.84 ns (543.85 M iter/s)` | `1.84 ns (542.30 M iter/s)` |

## Disassembly

### `linux-x64`
- [bun-1.3.14-ftl.txt](./disasm/linux-x64/bun-1.3.14-ftl.txt) — `runRound` bytecode `112` (x86-64 asm), `mulwide` bytecode `282` (asm span `671` B, not inlined)
- [bun-1.4.5-ftl.txt](./disasm/linux-x64/bun-1.4.5-ftl.txt) — `mulwide` bytecode `292`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [bun-1.5.0-ftl.txt](./disasm/linux-x64/bun-1.5.0-ftl.txt) — `mulwide` bytecode `292`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [node-18.20.8-mulwide.txt](./disasm/linux-x64/node-18.20.8-mulwide.txt) — `524` bytes
- [node-18.20.8-runround.txt](./disasm/linux-x64/node-18.20.8-runround.txt) — `936` bytes
- [node-24.24.0-mulwide.txt](./disasm/linux-x64/node-24.24.0-mulwide.txt) — `480` bytes
- [node-24.24.0-runround.txt](./disasm/linux-x64/node-24.24.0-runround.txt) — `932` bytes
- [node-26.15.1-mulwide.txt](./disasm/linux-x64/node-26.15.1-mulwide.txt) — `480` bytes
- [node-26.15.1-runround.txt](./disasm/linux-x64/node-26.15.1-runround.txt) — `928` bytes

### `darwin-arm64`
- [bun-1.3.14-ftl.txt](./disasm/darwin-arm64/bun-1.3.14-ftl.txt) — `runRound` bytecode `112`, `mulwide` bytecode `282` (arm64 asm, not inlined)
- [bun-1.4.5-ftl.txt](./disasm/darwin-arm64/bun-1.4.5-ftl.txt) — `mulwide` bytecode `292`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [bun-1.5.0-ftl.txt](./disasm/darwin-arm64/bun-1.5.0-ftl.txt) — `mulwide` bytecode `292`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [node-18.20.8-mulwide.txt](./disasm/darwin-arm64/node-18.20.8-mulwide.txt) — `472` bytes
- [node-18.20.8-runround.txt](./disasm/darwin-arm64/node-18.20.8-runround.txt) — `908` bytes
- [node-24.22.3-mulwide.txt](./disasm/darwin-arm64/node-24.22.3-mulwide.txt) — `396` bytes
- [node-24.22.3-runround.txt](./disasm/darwin-arm64/node-24.22.3-runround.txt) — `808` bytes
- [node-24.24.0-mulwide.txt](./disasm/darwin-arm64/node-24.24.0-mulwide.txt) — `396` bytes
- [node-24.24.0-runround.txt](./disasm/darwin-arm64/node-24.24.0-runround.txt) — `808` bytes
- [node-26.15.1-mulwide.txt](./disasm/darwin-arm64/node-26.15.1-mulwide.txt) — `404` bytes
- [node-26.15.1-runround.txt](./disasm/darwin-arm64/node-26.15.1-runround.txt) — `808` bytes

> Note: `runRound` is smaller here than in the ESM variants (`932` B vs `1060` B on Node `24.24.0`) because `mulwide` is a local `const` binding instead of an ESM import, so TurboFan omits the prologue TDZ (`the_hole_value`) check and `wrong call target` deopt guard.

