# `repeat-runs`

> Every benchmark again, five separate processes each, to show how much a result moves from one process to the next.

The files in each variant's `results/` come from one process per engine. Here, each engine and variant ran in five separate processes on both `darwin-arm64` (30 December 2026) and `linux-x64` (31 December 2026). On `darwin-arm64`, the five differ by at most `0.06 ns`, except on Bun `1.4.5` and `1.5.0`, where 2 of 50 processes ran about 2.4× slower.

## What was run

[`repeat.mjs`](./repeat.mjs) runs the unchanged `benchmark.*` files: five passes over all 54 cells, one process at a time, in a shuffled order within each pass. It checks every engine's version first, logs per-cell progress to `stderr`, and verifies every checksum.

- **`darwin-arm64`:** Apple M1 Pro, macOS 26.7.3, AC power, unpinned, with other programs open.
- **`linux-x64`:** Intel(R) Core(TM) i5-8350U CPU @ 1.70GHz, Linux `7.4.0-6-cachyos`, unlocked (full frequency scaling `400–3600 MHz`, unpinned).
- **Engines:** the same versions as `run.sh`, plus V8 `16.2.97` with `--no-turbolev`.

## What the results show

### `darwin-arm64` (median of five `Best` values, ns/iter)

| Runtime | `0-hardcoded` | `1-file-scoped` | `2-imported-esm` | `3-imported-cjs` | `4-aliased-esm` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Node.js `18.20.8` | `1.63` | `1.63` | **`3.10`** (`1.90×`) | `1.63` | `1.63` |
| Node.js `24.24.0` | `1.44` | `1.44` | **`2.63`** (`1.83×`) | `1.45` | `1.45` |
| Node.js `26.15.1` | `1.57` | `1.57` | **`2.71`** (`1.73×`) | `1.57` | `1.57` |
| V8 `16.2.97` | `3.28` | `3.28` | `3.30` (`1.01×`) | — | `3.28` |
| V8 `16.2.97` (`--no-turbolev`) | `1.55` | `1.55` | **`2.79`** (`1.80×`) | — | `1.55` |
| Bun `1.3.14` | `5.00` | `5.00` | `5.00` | `4.49` | `5.00` |
| Bun `1.4.5` | `1.84` | `1.84` | `1.84` | `1.84` | `1.84` |
| Bun `1.5.0` | `1.84` | `1.84` | `1.84` | `1.84` | `1.84` |
| SpiderMonkey `161.0.1` (default) | `7.17` | `8.99` | `8.90` | — | `8.99` |
| SpiderMonkey `161.0.1` (`--small-function-length=300`) | `3.43` | **`4.62`** (`1.35×`) | **`4.63`** (`1.35×`) | — | **`4.62`** (`1.35×`) |
| SpiderMonkey `162.0` (default) | `7.17` | `7.18` | `7.18` | — | `7.15` |
| SpiderMonkey `162.0` (`--small-function-length=300`) | `3.41` | `3.42` | `3.42` | — | `3.43` |

### `linux-x64` (unlocked, median of five `Best` values, ns/iter)

| Runtime | `0-hardcoded` | `1-file-scoped` | `2-imported-esm` | `3-imported-cjs` | `4-aliased-esm` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Node.js `18.20.8` | `5.45` | `5.45` | **`12.57`** (`2.31×`) | `4.74` | `5.45` |
| Node.js `24.24.0` | `5.03` | `5.03` | **`9.13`** (`1.82×`) | `5.14` | `5.03` |
| Node.js `26.15.1` | `5.03` | `5.24` | **`9.22`** (`1.76×`*) | `4.92` | `5.03` |
| V8 `16.2.97` | `15.30` | `15.20` | `16.12` (`1.06×`) | — | `15.10` |
| V8 `16.2.97` (`--no-turbolev`) | `5.82` | `5.82` | **`10.34`** (`1.78×`) | — | `5.83` |
| Bun `1.3.14` | `24.41` | `24.51` | `24.73` (`1.01×`) | `23.12` | `24.45` |
| Bun `1.4.5` | `5.44` | `5.44` | `5.44` (`1.00×`) | `5.44` | `5.44` |
| Bun `1.5.0` | `5.44` | `5.44` | `5.44` (`1.00×`) | `5.44` | `5.44` |
| SpiderMonkey `161.0.1` (default) | `23.47` | `28.55` | `27.26` | — | `28.55` |
| SpiderMonkey `161.0.1` (`--small-function-length=300`) | `15.42` | **`20.26`** (`1.31×`) | **`20.33`** (`1.32×`) | — | **`20.40`** (`1.32×`) |
| SpiderMonkey `162.0` (default) | `23.06` | `24.11` | `24.43` | — | `24.23` |
| SpiderMonkey `162.0` (`--small-function-length=300`) | `15.42` | `15.42` (`1.00×`) | `15.42` (`1.00×`) | — | `15.41` (`1.00×`) |

<sub>*Using the `min` (`5.03 ns`) or `0-hardcoded`/`4-aliased-esm` median (`5.03 ns`) gives `1.83×`, matching the locked `1000 MHz` result. Several pass-1 runs on `linux-x64` had slight unlocked frequency-scaling spikes (e.g. `node-26.15.1` `0-hardcoded` `7.13 ns`, `bun-1.3.14` `1-file-scoped` `27.67 ns`).</sub>

Ratios use the same baselines as the [top-level README](../README.md): `1-file-scoped`, or `0-hardcoded` for SpiderMonkey.

**Bun `1.4.5` and `1.5.0` concurrent-JIT inlining race.** On `darwin-arm64`, 2 of their 50 processes were slow (`4.42 ns` on `1.4.5` `2-imported-esm`, `4.30 ns` on `1.5.0` `1-file-scoped`); the other 48 took `1.84 ns`. On `linux-x64`, 0 of 50 hit the slow state (`5.11–6.29 ns` across all 50). The cause is a concurrent JIT race where `runRound` compiles to FTL with a `DirectCall` instead of inlining `mulwide`.

**Bun disassembly status.** `BUN_JSC_dumpFTLDisassembly=true` triggers that `DirectCall` race nearly every time under default concurrent JIT. Both `disasm/linux-x64/` (`5.19–5.44 ns`) and `disasm/darwin-arm64/` (`1.84–1.88 ns` median) `bun-1.4.5`/`1.5.0` dumps were regenerated with `BUN_JSC_useConcurrentJIT=false` (`DirectCall=0`, inlined).

## Files

| File | What it is |
| --- | --- |
| [`2026-12-30-macos-arm64-repeat-runs.results.txt`](./2026-12-30-macos-arm64-repeat-runs.results.txt) | `darwin-arm64`: every process's `Best`, with median, min, and max for each cell. |
| [`2026-12-31-linux-x64-repeat-runs.results.txt`](./2026-12-31-linux-x64-repeat-runs.results.txt) | `linux-x64` (unlocked): every process's `Best`, with median, min, and max for each cell. |
| [`repeat.mjs`](./repeat.mjs) | The script. It needs the same engines as `run.sh`, resolving Node.js via `fnm`, `nvm`, or `PATH`. |

To run it again, from the repository root:

```bash
node repeat-runs/repeat.mjs 5 > repeat-runs/YYYY-MM-DD-HOST-repeat-runs.results.txt
```
