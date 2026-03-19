# Quick Start

## 1. Initialize your project

```bash
cd /your/project
ai-rsk init
```

This presents an interactive setup where you choose:
- **Compliance profiles**: GDPR/RGPD, EU AI Act, SEO, Accessibility
- **Environment mode**: Development, Production, or Auto
- **Region**: EU region auto-activates GDPR

It generates:
- `ai-rsk.config.yaml` with your selections
- `SECURITY_RULES.md` - the LLM-facing security contract
- LLM discipline files (for 16 AI coding tools)
- Git hooks (pre-commit + pre-push)
- Prebuild hook in `package.json` (JS/TS)

## 2. Scan

```bash
ai-rsk                # Scan current directory (no subcommand needed)
ai-rsk scan --strict  # Block on warnings too
ai-rsk scan --full    # Block on everything
ai-rsk scan --gdpr    # Add GDPR checks
ai-rsk scan --ai-act  # Add EU AI Act checks
ai-rsk scan --seo     # Add SEO checks
ai-rsk scan --a11y    # Add accessibility checks
ai-rsk scan --all     # All profiles
ai-rsk scan --json    # JSON output for CI/CD
```

## 3. Fix and re-scan

The output tells you exactly what to fix, with CWE links and code examples. Fix, re-run, repeat until exit code 0.

## 4. The report

After each scan, ai-rsk writes `.ai-rsk/report.md` with a Security Score (0-100). This file is the LLM's mandatory reading before any coding session.

## 5. Stay up to date

```bash
ai-rsk update
```
