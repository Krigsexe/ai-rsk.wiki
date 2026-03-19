# Architecture

ai-rsk has a 3-layer detection pipeline with tree-sitter AST filtering.

## Layer 1 - Built-in Rules (offline, deterministic, AST-filtered)

67 YAML rules compiled into the binary via `include_str!`. Each rule has:
- Pattern(s): regex matching vulnerable code
- Negation: regex that satisfies the rule (e.g., `helmet()` satisfies missing headers)
- Agnostic negation: project-wide vs per-file check
- Category: which profile activates the rule
- CWE reference: verified on cwe.mitre.org

Tree-sitter AST filter eliminates false positives in comments and Python docstrings. Regex detects patterns, tree-sitter filters context.

Minified files (first line > 500 chars) are auto-skipped.

## Layer 2 - External Tools

| Tool | What it does |
|------|-------------|
| Semgrep | SAST with 2000+ community rules, taint analysis |
| Gitleaks | Secret detection in code and git history |
| osv-scanner | Known CVE in dependencies |
| knip | Dead code/deps detection (JS/TS, required) |

All auto-installed, auto-updated at each scan.

## Layer 3 - Project Analysis

18 checks in `analyze.rs` that verify project structure:
- Tests, CI/CD, README presence
- Dead dependencies, deprecated packages
- Console.log stripping mechanism
- Tamper detection (bypass attempts)
- Lockfile, .env gitignore, Dockerfile USER
- Cookie banner, privacy page (GDPR)
- robots.txt, sitemap, viewport, canonical (SEO)

## File Structure

```
src/
  main.rs           - Pipeline orchestration, default command (ai-rsk = ai-rsk scan)
  cli.rs            - Clap CLI (scan, init, check, update)
  config.rs         - YAML config loading
  detect.rs         - Ecosystem detection (JS, Python, Go, Rust)
  rules.rs          - Layer 1 scan engine, AST integration
  runner.rs         - Layer 2 external tools
  analyze.rs        - Layer 3 project analysis
  tools.rs          - Tool management (install, update, GitHub Releases)
  types.rs          - Types, security score, report writer
  init.rs           - Interactive init, LLM discipline for 16 tools
  embedded_rules.rs - 67 include_str! entries
  ast_filter.rs     - Tree-sitter AST filter (Python, JS/TS)
  version.rs        - Version check, self-update
rules/              - 67 YAML rule files
tests/fixtures/     - Vulnerable + safe fixtures
```

## LLM Integration

ai-rsk generates discipline files for 16 AI coding tools:
Claude Code, Cursor, Copilot, Windsurf, Cline, Gemini CLI, Codex CLI, Aider, Roo, Kiro, Continue, JetBrains AI, Amazon Q, Tabnine, Augment, Zed.

Each file contains the security contract adapted to the selected profiles.
