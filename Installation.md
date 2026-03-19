# Installation

## Pre-built binaries (recommended)

Download from [Releases](https://github.com/Krigsexe/ai-rsk/releases):

| Platform | File |
|----------|------|
| macOS (Apple Silicon) | `ai-rsk-aarch64-apple-darwin.tar.gz` |
| macOS (Intel) | `ai-rsk-x86_64-apple-darwin.tar.gz` |
| Linux (x64) | `ai-rsk-x86_64-unknown-linux-musl.tar.gz` |
| Linux (ARM64) | `ai-rsk-aarch64-unknown-linux-gnu.tar.gz` |
| Windows (x64) | `ai-rsk-x86_64-pc-windows-msvc.zip` |

```bash
# Linux/macOS:
tar -xzf ai-rsk-x86_64-unknown-linux-musl.tar.gz
sudo mv ai-rsk /usr/local/bin/

# Windows: extract the zip, add ai-rsk.exe to your PATH
```

## From crates.io

```bash
cargo install ai-rsk
```

## From source

Requires Rust 1.85+:

```bash
cargo install --git https://github.com/Krigsexe/ai-rsk
```

## Verify

```bash
ai-rsk --version
ai-rsk --help
```

## Update

```bash
ai-rsk update
```

## External tools

ai-rsk automatically installs and manages 4 external tools:

| Tool | Purpose | Auto-installed |
|------|---------|----------------|
| Semgrep | Static analysis (SAST) | Yes (pip/pipx/brew) |
| Gitleaks | Secret detection | Yes (brew/go/binary) |
| osv-scanner | CVE in dependencies | Yes (go/brew/binary) |
| knip | Dead code detection (JS/TS only) | Yes (npm) |

You don't need to install these manually. ai-rsk handles it.

Recommended tools (not required):
- **rtk** - Token-optimized CLI proxy
- **cargo-audit** - Rust dependency auditing
