# ai-rsk Wiki

Security gate for AI-generated code. Blocks the build until vulnerabilities are fixed.

## Quick Links

- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Compliance Profiles](Compliance-Profiles)
- [Rules Reference](Rules-Reference)
- [Configuration](Configuration)
- [Architecture](Architecture)
- [FAQ](FAQ)
- [Changelog](Changelog)

## What is ai-rsk?

ai-rsk is a single Rust binary that blocks your build (exit code 1) when security issues are detected in your code. It targets AI-generated code specifically because LLMs produce functional code with recurring security flaws that non-developers ship to production.

**55 built-in rules** | **5 compliance profiles** | **73 total detections** | **Cross-platform**

```
cargo install ai-rsk
```

## How it works

1. `ai-rsk init` - Sets up your project with security rules, LLM discipline files, and git hooks
2. `ai-rsk scan` - Scans your code with 55 regex rules + Semgrep + Gitleaks + osv-scanner
3. Exit code 1 = build blocked. The LLM reads the report, fixes the issues, rebuilds.
