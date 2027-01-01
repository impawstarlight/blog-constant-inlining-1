# `4-aliased-esm`

Imports `LOW_16 as _LOW_16` from `./low_16.mjs` and aliases it to a top-level `const LOW_16 = _LOW_16`.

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
| [Node.js `18.20.8`](./results/linux-x64/node-18.20.8.txt) | `13.14 ns (76.13 M iter/s)` | `13.50 ns (74.08 M iter/s)` |
| [Node.js `24.24.0`](./results/linux-x64/node-24.24.0.txt) | `12.12 ns (82.49 M iter/s)` | `12.88 ns (77.62 M iter/s)` |
| [Node.js `26.15.1`](./results/linux-x64/node-26.15.1.txt) | `12.11 ns (82.55 M iter/s)` | `12.29 ns (81.37 M iter/s)` |
| [V8 `16.2.97` (`jsvu`*)](./results/linux-x64/v8-16.2.97.txt) | `37.48 ns (26.68 M iter/s)` | `39.49 ns (25.32 M iter/s)` |
| [Bun `1.3.14`](./results/linux-x64/bun-1.3.14.txt) | `59.02 ns (16.94 M iter/s)` | `60.36 ns (16.57 M iter/s)` |
| [Bun `1.4.5`](./results/linux-x64/bun-1.4.5.txt) | `13.12 ns (76.22 M iter/s)` | `13.59 ns (73.57 M iter/s)` |
| [Bun `1.5.0`](./results/linux-x64/bun-1.5.0.txt) | `13.12 ns (76.24 M iter/s)` | `13.24 ns (75.56 M iter/s)` |
| [SpiderMonkey `161.0.1` (default)](./results/linux-x64/spidermonkey-161.0.1.txt) | `68.77 ns (14.54 M iter/s)` | `69.59 ns (14.37 M iter/s)` |
| [SpiderMonkey `161.0.1` (`--small-function-length=300`)](./results/linux-x64/spidermonkey-161.0.1.txt) | `48.72 ns (20.52 M iter/s)` | `50.01 ns (19.99 M iter/s)` |
| [SpiderMonkey `162.0` (default)](./results/linux-x64/spidermonkey-162.0.txt) | `58.42 ns (17.12 M iter/s)` | `67.66 ns (14.78 M iter/s)` |
| [SpiderMonkey `162.0` (`--small-function-length=300`)](./results/linux-x64/spidermonkey-162.0.txt) | `38.45 ns (26.01 M iter/s)` | `40.82 ns (24.50 M iter/s)` |

## Results — `darwin-arm64` (Apple M1 Pro, AC power, unpinned, `Checksum: f04cd0ad`)

| Runtime | Best | Median |
| :--- | ---: | ---: |
| [Node.js `18.20.8`](./results/darwin-arm64/node-18.20.8.txt) | `1.63 ns (614.03 M iter/s)` | `1.64 ns (609.88 M iter/s)` |
| [Node.js `24.22.3`](./results/darwin-arm64/node-24.22.3.txt) | `1.44 ns (692.16 M iter/s)` | `1.45 ns (688.63 M iter/s)` |
| [Node.js `24.24.0`](./results/darwin-arm64/node-24.24.0.txt) | `1.44 ns (692.20 M iter/s)` | `1.45 ns (690.45 M iter/s)` |
| [Node.js `26.15.1`](./results/darwin-arm64/node-26.15.1.txt) | `1.57 ns (638.50 M iter/s)` | `1.57 ns (638.06 M iter/s)` |
| [V8 `16.2.97` (`jsvu`*)](./results/darwin-arm64/v8-16.2.97.txt) | `3.28 ns (304.88 M iter/s)` | `3.29 ns (303.95 M iter/s)` |
| [Bun `1.3.14`](./results/darwin-arm64/bun-1.3.14.txt) | `5.00 ns (200.18 M iter/s)` | `5.02 ns (199.26 M iter/s)` |
| [Bun `1.4.5`](./results/darwin-arm64/bun-1.4.5.txt) | `1.84 ns (544.02 M iter/s)` | `1.84 ns (542.12 M iter/s)` |
| [Bun `1.5.0`](./results/darwin-arm64/bun-1.5.0.txt) | `1.84 ns (543.90 M iter/s)` | `1.84 ns (543.72 M iter/s)` |
| [SpiderMonkey `161.0.1` (default)](./results/darwin-arm64/spidermonkey-161.0.1.txt) | `8.99 ns (111.29 M iter/s)` | `9.03 ns (110.76 M iter/s)` |
| [SpiderMonkey `161.0.1` (`--small-function-length=300`)](./results/darwin-arm64/spidermonkey-161.0.1.txt) | `4.62 ns (216.35 M iter/s)` | `4.65 ns (214.97 M iter/s)` |
| [SpiderMonkey `162.0` (default)](./results/darwin-arm64/spidermonkey-162.0.txt) | `7.17 ns (139.40 M iter/s)` | `7.22 ns (138.58 M iter/s)` |
| [SpiderMonkey `162.0` (`--small-function-length=300`)](./results/darwin-arm64/spidermonkey-162.0.txt) | `3.39 ns (295.19 M iter/s)` | `3.70 ns (270.58 M iter/s)` |

## Disassembly

### `linux-x64`
- [bun-1.3.14-ftl.txt](./disasm/linux-x64/bun-1.3.14-ftl.txt) — `runRound` bytecode `112` (x86-64 asm), `mulwide` bytecode `282` (asm span `671` B, not inlined)
- [bun-1.4.5-ftl.txt](./disasm/linux-x64/bun-1.4.5-ftl.txt) — `mulwide` bytecode `292`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [bun-1.5.0-ftl.txt](./disasm/linux-x64/bun-1.5.0-ftl.txt) — `mulwide` bytecode `292`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [node-18.20.8-mulwide.txt](./disasm/linux-x64/node-18.20.8-mulwide.txt) — `524` bytes
- [node-18.20.8-runround.txt](./disasm/linux-x64/node-18.20.8-runround.txt) — `1068` bytes
- [node-24.24.0-mulwide.txt](./disasm/linux-x64/node-24.24.0-mulwide.txt) — `480` bytes
- [node-24.24.0-runround.txt](./disasm/linux-x64/node-24.24.0-runround.txt) — `1060` bytes
- [node-26.15.1-mulwide.txt](./disasm/linux-x64/node-26.15.1-mulwide.txt) — `480` bytes
- [node-26.15.1-runround.txt](./disasm/linux-x64/node-26.15.1-runround.txt) — `1056` bytes

### `darwin-arm64`
- [bun-1.3.14-ftl.txt](./disasm/darwin-arm64/bun-1.3.14-ftl.txt) — `mulwide` bytecode `282`, `runRound` bytecode `112` (arm64 asm, not inlined)
- [bun-1.4.5-ftl.txt](./disasm/darwin-arm64/bun-1.4.5-ftl.txt) — `mulwide` bytecode `292`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [bun-1.5.0-ftl.txt](./disasm/darwin-arm64/bun-1.5.0-ftl.txt) — `mulwide` bytecode `292`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [node-18.20.8-mulwide.txt](./disasm/darwin-arm64/node-18.20.8-mulwide.txt) — `472` bytes
- [node-18.20.8-runround.txt](./disasm/darwin-arm64/node-18.20.8-runround.txt) — `1028` bytes
- [node-24.22.3-mulwide.txt](./disasm/darwin-arm64/node-24.22.3-mulwide.txt) — `396` bytes
- [node-24.22.3-runround.txt](./disasm/darwin-arm64/node-24.22.3-runround.txt) — `928` bytes
- [node-24.24.0-mulwide.txt](./disasm/darwin-arm64/node-24.24.0-mulwide.txt) — `396` bytes
- [node-24.24.0-runround.txt](./disasm/darwin-arm64/node-24.24.0-runround.txt) — `928` bytes
- [node-26.15.1-mulwide.txt](./disasm/darwin-arm64/node-26.15.1-mulwide.txt) — `404` bytes
- [node-26.15.1-runround.txt](./disasm/darwin-arm64/node-26.15.1-runround.txt) — `928` bytes

<sub>*`jsvu`'s standalone V8 `16.2.97` build enables Turbolev by default (slower overall on this kernel, masking the import cliff; `--no-turbolev` reproduces the same ~1.8× cliff) and is compiled without `--print-opt-code`.</sub>
