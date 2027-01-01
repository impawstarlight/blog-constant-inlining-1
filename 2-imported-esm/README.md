# `2-imported-esm`

Imports `LOW_16` from `./low_16.mjs` (ESM live binding).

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
| [Node.js `18.20.8`](./results/linux-x64/node-18.20.8.txt) | `30.30 ns (33.00 M iter/s)` | `31.33 ns (31.92 M iter/s)` |
| [Node.js `24.24.0`](./results/linux-x64/node-24.24.0.txt) | `22.07 ns (45.31 M iter/s)` | `22.77 ns (43.92 M iter/s)` |
| [Node.js `26.15.1`](./results/linux-x64/node-26.15.1.txt) | `22.21 ns (45.02 M iter/s)` | `22.76 ns (43.93 M iter/s)` |
| [V8 `16.2.97` (`jsvu`*)](./results/linux-x64/v8-16.2.97.txt) | `38.85 ns (25.74 M iter/s)` | `42.26 ns (23.66 M iter/s)` |
| [Bun `1.3.14`](./results/linux-x64/bun-1.3.14.txt) | `59.12 ns (16.92 M iter/s)` | `60.97 ns (16.40 M iter/s)` |
| [Bun `1.4.5`](./results/linux-x64/bun-1.4.5.txt) | `13.11 ns (76.26 M iter/s)` | `13.21 ns (75.70 M iter/s)` |
| [Bun `1.5.0`](./results/linux-x64/bun-1.5.0.txt) | `12.39 ns (80.70 M iter/s)` | `13.07 ns (76.53 M iter/s)` |
| [SpiderMonkey `161.0.1` (default)](./results/linux-x64/spidermonkey-161.0.1.txt) | `65.69 ns (15.22 M iter/s)` | `68.53 ns (14.59 M iter/s)` |
| [SpiderMonkey `161.0.1` (`--small-function-length=300`)](./results/linux-x64/spidermonkey-161.0.1.txt) | `48.87 ns (20.46 M iter/s)` | `50.17 ns (19.93 M iter/s)` |
| [SpiderMonkey `162.0` (default)](./results/linux-x64/spidermonkey-162.0.txt) | `58.87 ns (16.99 M iter/s)` | `61.36 ns (16.30 M iter/s)` |
| [SpiderMonkey `162.0` (`--small-function-length=300`)](./results/linux-x64/spidermonkey-162.0.txt) | `37.19 ns (26.89 M iter/s)` | `39.83 ns (25.11 M iter/s)` |

## Results — `darwin-arm64` (Apple M1 Pro, AC power, unpinned, `Checksum: f04cd0ad`)

| Runtime | Best | Median |
| :--- | ---: | ---: |
| [Node.js `18.20.8`](./results/darwin-arm64/node-18.20.8.txt) | `3.10 ns (322.76 M iter/s)` | `3.13 ns (319.22 M iter/s)` |
| [Node.js `24.22.3`](./results/darwin-arm64/node-24.22.3.txt) | `2.63 ns (379.71 M iter/s)` | `2.66 ns (376.31 M iter/s)` |
| [Node.js `24.24.0`](./results/darwin-arm64/node-24.24.0.txt) | `2.63 ns (379.72 M iter/s)` | `2.64 ns (378.77 M iter/s)` |
| [Node.js `26.15.1`](./results/darwin-arm64/node-26.15.1.txt) | `2.71 ns (368.87 M iter/s)` | `2.72 ns (368.14 M iter/s)` |
| [V8 `16.2.97` (`jsvu`*)](./results/darwin-arm64/v8-16.2.97.txt) | `3.30 ns (303.03 M iter/s)` | `3.34 ns (299.22 M iter/s)` |
| [Bun `1.3.14`](./results/darwin-arm64/bun-1.3.14.txt) | `5.00 ns (200.18 M iter/s)` | `5.01 ns (199.45 M iter/s)` |
| [Bun `1.4.5`](./results/darwin-arm64/bun-1.4.5.txt) | `1.84 ns (543.92 M iter/s)` | `1.93 ns (516.91 M iter/s)` |
| [Bun `1.5.0`](./results/darwin-arm64/bun-1.5.0.txt) | `1.84 ns (543.92 M iter/s)` | `1.84 ns (542.69 M iter/s)` |
| [SpiderMonkey `161.0.1` (default)](./results/darwin-arm64/spidermonkey-161.0.1.txt) | `8.91 ns (112.24 M iter/s)` | `9.07 ns (110.30 M iter/s)` |
| [SpiderMonkey `161.0.1` (`--small-function-length=300`)](./results/darwin-arm64/spidermonkey-161.0.1.txt) | `4.63 ns (216.17 M iter/s)` | `4.68 ns (213.53 M iter/s)` |
| [SpiderMonkey `162.0` (default)](./results/darwin-arm64/spidermonkey-162.0.txt) | `7.17 ns (139.55 M iter/s)` | `7.20 ns (138.86 M iter/s)` |
| [SpiderMonkey `162.0` (`--small-function-length=300`)](./results/darwin-arm64/spidermonkey-162.0.txt) | `3.39 ns (294.85 M iter/s)` | `3.69 ns (270.72 M iter/s)` |

## Disassembly

### `linux-x64`
- [bun-1.3.14-ftl.txt](./disasm/linux-x64/bun-1.3.14-ftl.txt) — `runRound` bytecode `112` (x86-64 asm), `mulwide` bytecode `282` (asm span `671` B, not inlined)
- [bun-1.4.5-ftl.txt](./disasm/linux-x64/bun-1.4.5-ftl.txt) — `mulwide` bytecode `292`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [bun-1.5.0-ftl.txt](./disasm/linux-x64/bun-1.5.0-ftl.txt) — `mulwide` bytecode `292`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [node-18.20.8-mulwide.txt](./disasm/linux-x64/node-18.20.8-mulwide.txt) — `760` bytes
- [node-18.20.8-runround.txt](./disasm/linux-x64/node-18.20.8-runround.txt) — `1040` bytes
- [node-24.24.0-mulwide.txt](./disasm/linux-x64/node-24.24.0-mulwide.txt) — `752` bytes
- [node-24.24.0-runround.txt](./disasm/linux-x64/node-24.24.0-runround.txt) — `1072` bytes
- [node-26.15.1-mulwide.txt](./disasm/linux-x64/node-26.15.1-mulwide.txt) — `752` bytes
- [node-26.15.1-runround.txt](./disasm/linux-x64/node-26.15.1-runround.txt) — `1072` bytes

### `darwin-arm64`
- [bun-1.3.14-ftl.txt](./disasm/darwin-arm64/bun-1.3.14-ftl.txt) — `mulwide` bytecode `282`, `runRound` bytecode `112` (arm64 asm, not inlined)
- [bun-1.4.5-ftl.txt](./disasm/darwin-arm64/bun-1.4.5-ftl.txt) — `mulwide` bytecode `292`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [bun-1.5.0-ftl.txt](./disasm/darwin-arm64/bun-1.5.0-ftl.txt) — `mulwide` bytecode `292`, `runRound` bytecode `112` (DFG/B3/Air IR only, inlined, `useConcurrentJIT=false`)
- [node-18.20.8-mulwide.txt](./disasm/darwin-arm64/node-18.20.8-mulwide.txt) — `632` bytes
- [node-18.20.8-runround.txt](./disasm/darwin-arm64/node-18.20.8-runround.txt) — `968` bytes
- [node-24.22.3-mulwide.txt](./disasm/darwin-arm64/node-24.22.3-mulwide.txt) — `556` bytes
- [node-24.22.3-runround.txt](./disasm/darwin-arm64/node-24.22.3-runround.txt) — `868` bytes
- [node-24.24.0-mulwide.txt](./disasm/darwin-arm64/node-24.24.0-mulwide.txt) — `556` bytes
- [node-24.24.0-runround.txt](./disasm/darwin-arm64/node-24.24.0-runround.txt) — `868` bytes
- [node-26.15.1-mulwide.txt](./disasm/darwin-arm64/node-26.15.1-mulwide.txt) — `564` bytes
- [node-26.15.1-runround.txt](./disasm/darwin-arm64/node-26.15.1-runround.txt) — `876` bytes

<sub>*`jsvu`'s standalone V8 `16.2.97` build enables Turbolev by default (slower overall on this kernel, masking the import cliff; `--no-turbolev` reproduces the same ~1.8× cliff) and is compiled without `--print-opt-code`.</sub>
