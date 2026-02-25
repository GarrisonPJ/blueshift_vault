# Native Vault (Pinocchio)

A SOL vault program built with [Pinocchio](https://github.com/anza-xyz/pinocchio) — a lightweight, `#![no_std]` framework for native Solana program development. Completed as part of the [Blueshift](https://blueshift.gg/) course challenge.

## Features

- **Deposit**: Transfer SOL into a PDA vault with manual account validation
- **Withdraw**: PDA-signed withdrawal of all vault funds

## Key Concepts

- Native `entrypoint!` and instruction dispatching (no Anchor)
- Manual account validation: signer checks, owner checks, PDA verification
- `TryFrom` trait for type-safe account deserialization
- `invoke_signed` for PDA-authorized CPI transfers
- `#![no_std]` environment — no standard library

## Build

```bash
cargo build-sbf
```

## Status

✅ Challenge passed

## Note

This project was completed with significant AI assistance as part of my learning journey.