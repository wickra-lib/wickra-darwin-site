# About Wickra Darwin

Wickra Darwin evolves trading strategies with a genetic search — mutating and
crossing JSON strategy specs, scoring each candidate with the Wickra backtest
engine at hundreds of thousands of backtests per second. An evolution is a JSON document —
**data, not code** — so the search runs in every one of ten languages and, for a
given seed, returns a byte-for-byte identical report.

## What makes it different

- **The genome is data.** A population of `StrategySpec` genomes — the same spec
  `wickra-backtest` runs — is evolved with genetic operators (mutation + crossover
  across the indicator search space).
- **122 000 to 448 000 backtests per second.** Each candidate is scored by the
  O(1)-per-tick engine; the rate grows with the population and the number of symbols, as
  the [benchmarks](/benchmarks) show. "AlphaZero for trading strategies."
- **The whole indicator space.** The search ranges over the 495 indicators the
  backtest registry resolves and their parameter ranges — real strategies, not toy signals.
- **Seeded and reproducible.** A fixed portable PRNG drives mutation and crossover,
  so a given seed produces the byte-identical report on every platform, pinned by a
  golden corpus in CI.

## Why it exists

Strategy search is usually one language, one bespoke loop, and rarely reproducible.
Wickra Darwin defines the search **once**, in Rust, and exposes it as a
JSON-over-C-ABI data API to Rust, Python, Node.js, WASM and — over a C ABI — C, C++,
C#, Go, Java and R. The spec is portable JSON, so the same evolution runs anywhere.

## Open source

The search core, the `wickra-darwin` command line and the bindings are developed in
[wickra-lib/wickra-darwin](https://github.com/wickra-lib/wickra-darwin). License:
[MIT](https://github.com/wickra-lib/wickra-darwin/blob/main/LICENSE-MIT) or
[Apache-2.0](https://github.com/wickra-lib/wickra-darwin/blob/main/LICENSE-APACHE).

## Disclaimer

An evolved strategy is a search result over historical data, not financial advice,
and past fitness does not predict future returns.
The [Wickra disclaimer](https://wickra.org/about#disclaimer) applies.
