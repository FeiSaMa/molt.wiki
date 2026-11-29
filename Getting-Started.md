# Getting Started

## Try a release

The current candidate is [v1.2.0rc10 for Linux x86_64](https://github.com/FeiSaMa/molt/releases/tag/v1.2.0rc10).
It provides Debian, RPM, and Arch packages and requires glibc 2.43+ and Python
3.11+. The packages are unsigned. Download the package for your distribution
and `SHA256SUMS`, verify the checksum, then install using your package manager.
The release page lists exact filenames and checksums. All currently published
releases are prereleases.

## Run a source quickstart

The synthetic example needs no model credentials or provider configuration. It
runs on Linux x86_64 and requires Bash, jq, uv, Python 3.12.13, and Rust. Follow
the [Project workspace quickstart](https://github.com/FeiSaMa/molt/blob/main/docs/operations/project-quickstart.md)
to run the example from a source checkout. It saves a prompt and config,
compares pinned reads before and after rollback, and prints the audit reason.

## Prepare a development checkout

```bash
git clone https://github.com/FeiSaMa/molt.git
cd molt
PYTHONDONTWRITEBYTECODE=1 uv sync --locked --python 3.12.13
cargo build --locked -p molt-kernel
bash examples/project-workspace.sh .venv/bin/molt target/debug/molt-kernel
```

See [Contributing](Contributing) for validation commands and
[Architecture](Architecture) for module responsibilities.
