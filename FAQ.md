# FAQ

## How do I suppress a false positive?

Add a comment on the line before the flagged code:

```javascript
// ai-rsk-ignore RULE_ID -- your justification here
localStorage.setItem('theme_token', 'dark');
```

The justification after `--` is mandatory. An ignore without reason is still flagged.

## Does ai-rsk work offline?

Layer 1 (67 built-in rules + tree-sitter AST filter) works fully offline. Layer 2 (Semgrep, Gitleaks, osv-scanner) needs internet for initial installation and rule updates. Layer 3 (project analysis) works offline.

## Why does ai-rsk block on warnings in --strict mode?

Because warnings are real issues that should be fixed. `--strict` enforces defense-in-depth. For AI-built projects, use `--full` which blocks on everything.

## Can the LLM bypass ai-rsk?

ai-rsk detects common bypass attempts:
- `ai-rsk scan || true` in package.json (BLOCK)
- `--no-verify` in CI (WARN)
- Removal from prebuild script (WARN)
- ai-rsk-ignore without justification (still flagged)

Anti-evasion (obfuscation, variable indirection, dataflow) is planned for v1.0.0.

## Why not just use Semgrep?

Semgrep is excellent. ai-rsk uses it. But Semgrep alone doesn't:
- Force installation (LLMs skip optional tools)
- Detect absence (no helmet, no CSP)
- Block the build (findings don't stop npm run build)
- Generate LLM discipline files
- Analyze project structure

ai-rsk is the orchestrator. Semgrep is one of its tools.

## What languages are supported?

| Language | Layer 1 Rules | Layer 2 (Semgrep) |
|----------|--------------|-------------------|
| JavaScript/TypeScript | 39 rules | Full |
| Python | 16 rules (Django 4, Flask 1, general 7, existing 4) | Full |
| Go | 2 rules | Full |
| Rust | Discipline only | Full |
| HTML | 5 rules | Partial |

## What is the Security Score?

A number from 0 to 100 calculated after each scan. Formula: `100 - (BLOCK * 15 + WARN * 5 + ADVISE * 1)`. Shown in terminal, JSON output, and report.md.

## How do I update ai-rsk?

```bash
ai-rsk update
```

This checks crates.io for a newer version and installs it. Uses cargo if available, otherwise downloads from GitHub Releases.

## How do I contribute rules?

Create a YAML file in `rules/` with: id, severity, cwe, patterns, message, fix. Add it to `embedded_rules.rs`. Create vulnerable + safe fixtures. Run `cargo test`. Submit a PR.
