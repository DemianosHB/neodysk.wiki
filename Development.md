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


UI development

Run the backend and the Vite dev server side by side. Vite proxies API calls to http://127.0.0.1:3000; set BACKEND_URL to point it elsewhere.

INFINIDYSK_CONFIG_DIR="$PWD/scrap/config" cargo run -p infinidysk
cd ui && npm ci && npm run dev

UI changes follow 
 
rust/DESIGN.md (amend it in the same commit when the design changes) and every page must stay usable on mobile.
Commits

[ Conventional Commits](https://www.conventionalcommits.org/): <type>(<scope>): <short imperative description>. PR titles describe the change for end users. Non-behavior work (CI, tests, docs, tooling) is chore(<scope>), never bare docs/ci/test. Breaking changes use !. Never edit CHANGELOG.md by hand (release-please owns it). Push once after the last commit — every push starts a CI run.

Never write media/release titles in commits, PRs, issues, code, tests or docs — redact as <release-name> and describe generically.

See [Contributing](https://chat.mistral.ai/code/01a21701-49e1-751c-839c-106b0db20a57/Contributing) for the full PR rules.

---

### Seitenname: `Contributing`

```markdown
# Contributing

PRs target the **`rust`** branch (1.x bug fixes go to `v1`). Read [`rust/AGENTS.md`](https://github.com/DemianosHB/neodysk/blob/rust/rust/AGENTS.md) first — it is binding for humans and AI agents alike.

## PR rules

- **Conventional Commits** for commits and the PR title: `<type>(<scope>): <short imperative description>`. The PR title describes the change for end users; commit messages carry the technical detail. Docs/CI/tooling work is `chore(<scope>)`, never bare `docs`/`ci`/`test`. Breaking changes use `!`. Never edit `CHANGELOG.md` by hand.
- Run the local checks for your change (`cargo fmt --all --check` plus the smallest test that exercises the behavior; skip builds for docs-only changes) and state in the PR what passed locally and what is left to CI.
- **Every PR must check the documentation and update it when needed:** the root [`README.md`](https://github.com/DemianosHB/neodysk/blob/rust/README.md) (and `rust/README.md` for changes under `rust/`) **and the wiki pages affected by the change** (this wiki). This applies to every PR — including code-only PRs that change user-facing behavior, settings, routes, config keys or images. The checklist in [`.github/PULL_REQUEST_TEMPLATE.md`](https://github.com/DemianosHB/neodysk/blob/rust/.github/PULL_REQUEST_TEMPLATE.md) enforces this item. If a change makes a wiki page stale, update the page in the same PR (wiki edits go to [github.com/DemianosHB/neodysk/wiki](https://github.com/DemianosHB/neodysk/wiki)).
- Never write media/release titles anywhere (commits, PRs, issues, code, tests, docs, logs): redact as `<release-name>`.
- Never post provider passwords or API keys in issues, PRs or logs.
- Agents never merge PRs; opening the PR and reporting its URL ends the handoff. Never force-push shared branches.

## Reporting bugs

Open an issue at [DemianosHB/neodysk/issues](https://github.com/DemianosHB/neodysk/issues) — see [Troubleshooting](Troubleshooting) for what to include (image tag, support pack, read trace for playback problems).

## Legal

By contributing you agree the project may use your contribution under the MIT license, and you confirm you have the rights to what you submit. See [Security and responsible use](Security-and-Responsible-Use).