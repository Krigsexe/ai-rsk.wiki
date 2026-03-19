<p align="center">
  <img src="https://res.cloudinary.com/dmlicmhuw/image/upload/v1773539798/airsk-sf_lp9ww8.png" alt="ai-rsk logo" width="150">
</p>

<h1 align="center">ai-rsk</h1>
<p align="center"><strong>Security gate for AI-generated code</strong></p>
<p align="center">
  Blocks the build until vulnerabilities are fixed. One Rust binary. 67 rules. 5 compliance profiles. Tree-sitter AST filter.
</p>

---

## Quick Links

| | |
|---|---|
| [Installation](Installation) | Pre-built binaries, crates.io, from source |
| [Quick Start](Quick-Start) | Init, scan, fix, report |
| [Compliance Profiles](Compliance-Profiles) | Security, GDPR, AI Act, SEO, Accessibility |
| [Rules Reference](Rules-Reference) | All 67 rules with CWE and severity |
| [Configuration](Configuration) | ai-rsk.config.yaml reference |
| [Architecture](Architecture) | 3-layer pipeline, file structure, LLM integration |
| [FAQ](FAQ) | False positives, offline mode, bypass detection |
| [Changelog](Changelog) | v0.1.0 to v0.7.1 |

---

## The Problem

87% of AI-generated PRs contain security vulnerabilities (DryRun Security, March 2026). LLMs produce functional code with:

- Tokens in `localStorage` (XSS = full account takeover)
- No security headers (CSP, HSTS, X-Frame-Options)
- `cors()` with wildcard (any website reads your API)
- `Math.random()` for crypto (predictable tokens)
- Hardcoded secrets (API keys in source code)

Non-developers who build with AI ship these patterns to production.

## The Solution

```
$ ai-rsk scan --all

ai-rsk v0.7.1 - Security Gate + Project Analysis
===================================================
  Profiles: security, gdpr, ai-act, seo, a11y
  [1/3] Running external tools...
  [2/3] Scanning 67 rules...
  [3/3] Analyzing project structure...
===================================================

[BLOCK] Token stored in localStorage - accessible to any XSS attack.
  File: src/auth.js:42
  Ref:  CWE-922 (https://cwe.mitre.org/data/definitions/922.html)
  Fix:  Move token to HttpOnly cookie.

===================================================
Security Score: 55/100
Result: BLOCKED (2B 2W 2A)
===================================================

  Next: Fix the 2 BLOCK findings first.
  After fixing, run ai-rsk scan to verify.
```

Exit code 1 = build fails. The LLM reads the report, fixes every issue, rebuilds. No exceptions.

## Install

```bash
cargo install ai-rsk
```

Or download from [Releases](https://github.com/Krigsexe/ai-rsk/releases).
