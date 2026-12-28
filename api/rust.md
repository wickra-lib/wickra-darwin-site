# Rust

The native crate. Run an evolution with `evolve`, or drive a `Darwin` handle with
the JSON command protocol every other binding uses.

```bash
cargo add wickra-darwin-core wickra-backtest
```

```rust
use std::collections::BTreeMap;
use wickra_backtest::Candle;
use wickra_darwin_core::{evolve, EvolveSpec};

let spec = EvolveSpec::from_json(SPEC).expect("valid spec");

let mut data: BTreeMap<String, Vec<Candle>> = BTreeMap::new();
// ... fill `data` with each symbol's candle history ...

let report = evolve(&data, &spec).expect("evolve");
for ranked in &report.best {
    println!("{}: {}", ranked.fitness, ranked.spec);
}
```

## More

- [crates.io/crates/wickra-darwin](https://crates.io/crates/wickra-darwin) - [docs.rs](https://docs.rs/wickra-darwin)
- [Source & examples](https://github.com/wickra-lib/wickra-darwin/tree/main/examples/rust)
- [EvolveSpec & search space](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/ARCHITECTURE.md)
