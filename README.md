# Introduction

I finally decided to get serious about learning algorithms and improve my solving problem skills. This repository is a collection of seveval algorithms impementations in rust.


## Resources


- https://liuzhenglaichn.gitbook.io/algorithm/array/kadane
- https://neetcode.io/roadmap


## Structure

This is a Cargo workspace. Every folder at the root is one algorithm, with its own `Cargo.toml` and its tests next to the code. All of them share the `target` folder at the root.

```bash
cargo test -p two-sum     # one algorithm
cargo test --workspace    # everything
```

Notes and diagrams that cover several algorithms are in [`docs`](docs). `learning-series` holds Rust language exercises, and `decorator-macros` is the macro crate they use.

## Add an algorithm

Run `cargo new --lib my-algorithm` at the root. Cargo adds it to the workspace.
