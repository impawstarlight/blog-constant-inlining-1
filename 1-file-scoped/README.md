# `1-file-scoped`

Declares `const LOW_16 = 0xffff` at the top of `mulwide.mjs`.

## Run

```bash
node benchmark.mjs
bun benchmark.mjs
spidermonkey-162.0 --module benchmark.mjs   # or with --small-function-length=300
v8 --module benchmark.mjs
```

Or regenerate everything from the repo root with `../run.sh`.

## Results — `linux-x64` (Intel Core i5-8350U, locked `1 GHz`, pinned to core `2`, `Checksum: f04cd0ad`)

| Runtime | Best | Median |
| :--- | ---: | ---: |
| [Node.js `18.20.8`](./results/linux-x64/node-18.20.8.txt) | `13.13 ns (76.14 M iter/s)` | `13.29 ns (75.25 M iter/s)` |
| [Node.js `24.24.0`](./results/linux-x64/node-24.24.0.txt) | `12.12 ns (82.53 M iter/s)` | `12.29 ns (81.38 M iter/s)` |
| [Node.js `26.15.1`](./results/linux-x64/node-26.15.1.txt) | `12.11 ns (82.58 M iter/s)` | `12.27 ns (81.50 M iter/s)` |
| [V8 `16.2.97` (`jsvu`*)](./results/linux-x64/v8-16.2.97.txt) | `36.55 ns (27.36 M iter/s)` | `38.53 ns (25.96 M iter/s)` |
| [Bun `1.3.14`](./results/linux-x64/bun-1.3.14.txt) | `59.14 ns (16.91 M iter/s)` | `59.96 ns (16.68 M iter/s)` |
| [Bun `1.4.5`](./results/linux-x64/bun-1.4.5.txt) | `13.11 ns (76.26 M iter/s)` | `13.37 ns (74.81 M iter/s)` |
| [Bun `1.5.0`](./results/linux-x64/bun-1.5.0.txt) | `12.35 ns (80.98 M iter/s)` | `12.92 ns (77.39 M iter/s)` |
| [SpiderMonkey `161.0.1` (default)](./results/linux-x64/spidermonkey-161.0.1.txt) | `68.87 ns (14.52 M iter/s)` | `69.52 ns (14.38 M iter/s)` |
| [SpiderMonkey `161.0.1` (`--small-function-length=300`)](./results/linux-x64/spidermonkey-161.0.1.txt) | `48.84 ns (20.47 M iter/s)` | `50.15 ns (19.94 M iter/s)` |
| [SpiderMonkey `162.0` (default)](./results/linux-x64/spidermonkey-162.0.txt) | `58.37 ns (17.13 M iter/s)` | `60.25 ns (16.60 M iter/s)` |
| [SpiderMonkey `162.0` (`--small-function-length=300`)](./results/linux-x64/spidermonkey-162.0.txt) | `37.41 ns (26.73 M iter/s)` | `39.05 ns (25.61 M iter/s)` |

## Results — `darwin-arm64` (Apple M1 Pro, AC power, unpinned, `Checksum: f04cd0ad`)

| Runtime | Best | Median |
| :--- | ---: | ---: |
| [Node.js `18.20.8`](./results/darwin-arm64/node-18.20.8.txt) | `1.63 ns (614.03 M iter/s)` | `1.64 ns (611.59 M iter/s)` |
| [Node.js `24.22.3`](./results/darwin-arm64/node-24.22.3.txt) | `1.44 ns (692.32 M iter/s)` | `1.47 ns (682.23 M iter/s)` |
| [Node.js `24.24.0`](./results/darwin-arm64/node-24.24.0.txt) | `1.44 ns (692.36 M iter/s)` | `1.45 ns (691.05 M iter/s)` |
| [Node.js `26.15.1`](./results/darwin-arm64/node-26.15.1.txt) | `1.57 ns (638.54 M iter/s)` | `1.57 ns (637.96 M iter/s)` |
| [V8 `16.2.97` (`jsvu`*)](./results/darwin-arm64/v8-16.2.97.txt) | `3.28 ns (304.88 M iter/s)` | `3.29 ns (303.77 M iter/s)` |
| [Bun `1.3.14`](./results/darwin-arm64/bun-1.3.14.txt) | `5.00 ns (200.18 M iter/s)` | `5.01 ns (199.58 M iter/s)` |
| [Bun `1.4.5`](./results/darwin-arm64/bun-1.4.5.txt) | `1.84 ns (543.90 M iter/s)` | `1.85 ns (540.92 M iter/s)` |
| [Bun `1.5.0`](./results/darwin-arm64/bun-1.5.0.txt) | `1.84 ns (543.80 M iter/s)` | `1.84 ns (542.13 M iter/s)` |
| [SpiderMonkey `161.0.1` (default)](./results/darwin-arm64/spidermonkey-161.0.1.txt) | `9.00 ns (111.14 M iter/s)` | `9.03 ns (110.79 M iter/s)` |
| [SpiderMonkey `161.0.1` (`--small-function-length=300`)](./results/darwin-arm64/spidermonkey-161.0.1.txt) | `4.62 ns (216.35 M iter/s)` | `4.65 ns (215.14 M iter/s)` |
| [SpiderMonkey `162.0` (default)](./results/darwin-arm64/spidermonkey-162.0.txt) | `7.18 ns (139.28 M iter/s)` | `7.21 ns (138.62 M iter/s)` |
| [SpiderMonkey `162.0` (`--small-function-length=300`)](./results/darwin-arm64/spidermonkey-162.0.txt) | `3.43 ns (291.57 M iter/s)` | `3.70 ns (270.58 M iter/s)` |

## Disassembly

### `linux-x64`
- [bun-1.3.14-ftl.txt](./disasm/linux-x64/bun-1.3.14-ftl.txt) — `runRound` bytecode `112` (x86-64 asm), `mulwide` bytecode `225` (asm span `671` B, not inlined)
- [bun-1.4.5-ftl.txt](./disasm/linux-x64/bun-1.4.5-ftl.txt) — `mulwide` bytecode `235`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [bun-1.5.0-ftl.txt](./disasm/linux-x64/bun-1.5.0-ftl.txt) — `mulwide` bytecode `235`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [node-18.20.8-mulwide.txt](./disasm/linux-x64/node-18.20.8-mulwide.txt) — `524` bytes
- [node-18.20.8-runround.txt](./disasm/linux-x64/node-18.20.8-runround.txt) — `1068` bytes
- [node-24.24.0-mulwide.txt](./disasm/linux-x64/node-24.24.0-mulwide.txt) — `480` bytes
- [node-24.24.0-runround.txt](./disasm/linux-x64/node-24.24.0-runround.txt) — `1060` bytes
- [node-26.15.1-mulwide.txt](./disasm/linux-x64/node-26.15.1-mulwide.txt) — `480` bytes
- [node-26.15.1-runround.txt](./disasm/linux-x64/node-26.15.1-runround.txt) — `1056` bytes

### `darwin-arm64`
- [bun-1.3.14-ftl.txt](./disasm/darwin-arm64/bun-1.3.14-ftl.txt) — `mulwide` bytecode `225`, `runRound` bytecode `112` (arm64 asm, not inlined)
- [bun-1.4.5-ftl.txt](./disasm/darwin-arm64/bun-1.4.5-ftl.txt) — `mulwide` bytecode `235`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [bun-1.5.0-ftl.txt](./disasm/darwin-arm64/bun-1.5.0-ftl.txt) — `mulwide` bytecode `235`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [node-18.20.8-mulwide.txt](./disasm/darwin-arm64/node-18.20.8-mulwide.txt) — `472` bytes
- [node-18.20.8-runround.txt](./disasm/darwin-arm64/node-18.20.8-runround.txt) — `1028` bytes
- [node-24.22.3-mulwide.txt](./disasm/darwin-arm64/node-24.22.3-mulwide.txt) — `396` bytes
- [node-24.22.3-runround.txt](./disasm/darwin-arm64/node-24.22.3-runround.txt) — `928` bytes
- [node-24.24.0-mulwide.txt](./disasm/darwin-arm64/node-24.24.0-mulwide.txt) — `396` bytes
- [node-24.24.0-runround.txt](./disasm/darwin-arm64/node-24.24.0-runround.txt) — `928` bytes
- [node-26.15.1-mulwide.txt](./disasm/darwin-arm64/node-26.15.1-mulwide.txt) — `404` bytes
- [node-26.15.1-runround.txt](./disasm/darwin-arm64/node-26.15.1-runround.txt) — `928` bytes

<sub>*`jsvu`'s standalone V8 `16.2.97` build enables Turbolev by default (slower overall on this kernel, masking the import cliff; `--no-turbolev` reproduces the same ~1.8× cliff) and is compiled without `--print-opt-code`.</sub>
