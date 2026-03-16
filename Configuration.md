# Configuration

ai-rsk is configured via `ai-rsk.config.yaml` at your project root.

## Full example

```yaml
# Compliance profiles (security is always active)
profiles:
  - "security"
  - "gdpr"

# Environment mode (development/production)
mode: "production"

# Region hint (eu = GDPR automatically active)
region: "eu"

# Timeout for external tools (seconds)
tool_timeout_seconds: 120

# Disable rules with mandatory justification
disabled_rules:
  - id: MISSING_CSP
    reason: "CSP is handled by Cloudflare, not in app code"
  - id: MISSING_HSTS
    reason: "HSTS is set at the reverse proxy level"

# Additional paths to exclude from scanning
exclude:
  - "generated/"
  - "migrations/"

# Semgrep rules to exclude (known false positives)
semgrep_exclude_rules:
  - "html.security.audit.missing-integrity.missing-integrity"
```

## Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| profiles | string[] | ["security"] | Active compliance profiles |
| mode | string | null | Environment mode filter |
| region | string | null | Region hint ("eu" activates gdpr) |
| tool_timeout_seconds | number | 120 | Timeout per external tool |
| max_ignores | number | null | Max ai-rsk-ignore comments allowed |
| disabled_rules | object[] | [] | Rules to disable (reason mandatory) |
| exclude | string[] | [] | Extra paths to exclude |
| semgrep_exclude_rules | string[] | [] | Semgrep rules to suppress |
| min_versions | map | {} | Minimum tool versions |

## Notes

- Unknown fields are rejected (typo protection via `deny_unknown_fields`)
- `disabled_rules` requires a non-empty `reason` for each rule
- `.yml` extension is also supported
