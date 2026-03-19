# Compliance Profiles

ai-rsk supports 5 compliance profiles. Security is always active. Others are opt-in.

## security (always active)

Covers OWASP Top 10, CWE Top 25, security headers, authentication, cryptography, input validation. 58 YAML rules (JS/TS, Python, Go, HTML) + core project checks.

## gdpr (--gdpr)

RGPD/GDPR compliance for EU data protection:

| Detection | Type | Severity |
|-----------|------|----------|
| TRACKING_NO_CONSENT | YAML | BLOCK |
| PII_IN_LOCALSTORAGE | YAML | WARN |
| NO_COOKIE_BANNER | Check | WARN |
| NO_PRIVACY_PAGE | Check | ADVISE |

Activated by: `--gdpr` flag, `profiles: ["gdpr"]` in config, or `region: "eu"`.

## ai-act (--ai-act)

EU AI Act compliance (enforceable August 2, 2026):

| Detection | Type | Severity |
|-----------|------|----------|
| AI_OUTPUT_NO_LABEL | YAML | WARN |
| SYSTEM_PROMPT_CLIENT_EXPOSED | YAML | BLOCK |
| LLM_CALL_NO_AUDIT_LOG | YAML | WARN |
| LLM_NO_TOKEN_LIMIT | YAML | WARN |

## seo (--seo)

SEO compliance checks:

| Detection | Type | Severity |
|-----------|------|----------|
| NO_ROBOTS_TXT | Check | ADVISE |
| ROBOTS_EXPOSES_SENSITIVE | Check | WARN |
| NO_SITEMAP | Check | ADVISE |
| NO_META_VIEWPORT | Check | ADVISE |
| NO_CANONICAL | Check | ADVISE |

## a11y (--a11y)

WCAG 2.2 Level A accessibility:

| Detection | Type | Severity |
|-----------|------|----------|
| IMG_NO_ALT | YAML | WARN |
| NO_HTML_LANG | YAML | WARN |
| FORM_NO_LABEL | YAML | WARN |

## Configuration

```yaml
# ai-rsk.config.yaml
profiles:
  - "security"
  - "gdpr"
  - "ai-act"
region: "eu"  # auto-activates gdpr
mode: "production"
```
