# AGENTS.md — construction-calc

A construction-math calculator with exact-rational dimensional arithmetic. The engine is a pure Rust crate (`calc-core` — no I/O, no UI dependencies) carrying a tagged value (scalar, length, area, volume, angle, weight, money) with dimension-aware promotion. Around it: `calc-wasm` driving a SvelteKit PWA frontend, `calc-cli`, and `calc-uniffi` bindings for mobile. **In TestFlight and working.**

## Shared context

Read the shared agent context first: `soul.md` and `memory.md` (especially §9) in the [agents repo](https://github.com/nuniesmith/agents).

## Rules

- **Architecture decisions need Jordan's explicit approval before building.** The App Store preparation (one-time **$9.99** price) is queued on exactly that gate — don't start it unasked.
- Exactness is the product: arithmetic stays exact-rational in `calc-core`. No floats in the engine, no rounding except at display.
- `calc-core` stays pure — no I/O, no UI, no platform dependencies. Platform concerns live in the wrapper crates.
- Verify with `cargo test` plus the frontend checks, and the repo CI (`ci.yml`, `ios.yml`) green on its own head before calling anything ready.
