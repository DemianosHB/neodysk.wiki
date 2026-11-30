# Development

PRs target the `rust` branch (1.x bug fixes go to `v1`). Read [`rust/AGENTS.md`](https://github.com/DemianosHB/neodysk/blob/rust/rust/AGENTS.md) before changing anything — it is the binding rule set (naming, crates, logging, commits, PRs).

## Setup

Requires [rustup](https://rustup.rs); the toolchain is pinned in [`rust/rust-toolchain.toml`](https://github.com/DemianosHB/neodysk/blob/rust/rust/rust-toolchain.toml). Work from the `rust/` directory.

## Checks

```sh
cd rust
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked

Local checks verify your change; PR CI (.github/workflows/rust-ci.yml) verifies the workspace. Tests use deterministic generated data and a loopback NNTP server — never live Usenet providers in CI.

With /dev/fuse and mount permission:
cargo test -p infinidysk --test repair_mount -- --ignored

With par2 installed, benchmark repair-under-playback on loopback NNTP:
cargo run --release --locked -p infinidysk-bench -- --scenario par2-