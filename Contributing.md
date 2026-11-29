# Contributing

Start with the [source quickstart](Getting-Started) and the repository's
[contribution guide](https://github.com/FeiSaMa/molt/blob/main/CONTRIBUTING.md).
The [architecture page](Architecture) describes module responsibilities and
invariants.

## Before opening an issue

Include the version or commit SHA, operating environment, minimal reproduction
command, exit code, expected and actual results, and sanitized output. Remove
credentials, private payloads, and real user state. Report security issues using
the repository's [security policy](https://github.com/FeiSaMa/molt/blob/main/SECURITY.md).

## Development and checks

Linux development uses Python 3.12.13, uv, and Rust. From the repository root:

```bash
PYTHONDONTWRITEBYTECODE=1 uv sync --locked --python 3.12.13
cargo build --locked -p molt-kernel
PYTHONDONTWRITEBYTECODE=1 uv run --locked --extra dev ruff check .
PYTHONDONTWRITEBYTECODE=1 uv run --locked --extra dev pytest -q
PYTHONDONTWRITEBYTECODE=1 uv run --locked python -m molt.schema validate --all
cargo test --locked -p molt-kernel --features fault-injection
cargo fmt --all -- --check
cargo clippy --locked -p molt-kernel --all-targets --features fault-injection -- -D warnings
```

Run focused checks first, then the relevant broader suite. Transaction changes
should cover conflicts, disconnects, idempotency, permissions, and recovery.
Use synthetic local state and do not put credentials in test output.

Pull requests should explain user-visible behavior, compatibility impact,
checks run, and untested scenarios. The repository uses Chinese Conventional
Commit subjects.
