# Changelog

## v0.7.2 (March 19, 2026)

### Bugfix: crates.io API
- `ai-rsk update` and version check failed with "Could not reach crates.io"
- Cause: crates.io requires a `User-Agent` header, curl without it gets HTTP 403
- Fix: added `User-Agent: ai-rsk` header, increased timeout from 3s to 5s

## v0.7.1 (March 19, 2026)

### UX, Pedagogy, Self-Scan Compliance
- Default command: `ai-rsk` without arguments = `ai-rsk scan`
- `ai-rsk update` command for self-updating
- Security Score (0-100) in terminal, JSON, and report.md
- CWE links to cwe.mitre.org in findings
- Guided next steps after scan ("Fix the 3 BLOCK findings first...")
- Progress indicators [1/3] [2/3] [3/3]
- Help with examples on every command
- Self-scan: ai-rsk passes its own scan at 100/100
- Documentation: ARCHITECTURE.md, SECURITY.md, README.md, ROADMAP.md updated

## v0.7.0 (March 19, 2026)

### Python Deep Coverage + Tree-sitter AST Filter
- 12 new Python rules: Django (4), Flask (1), Python general (7)
- Tree-sitter AST filter: eliminates false positives in comments and docstrings
- Automatic version check against crates.io
- Bug fixes: UTF-8 panic, Python detection expanded, SQL f-string regex tightened
- Tested on 6 real projects (Django 82K, Flask 70K, FastAPI 80K, HTTPie 34K) with 0 false positives

## v0.6.0 (March 16, 2026)

### Multi-language + Infrastructure
- Python rules: PICKLE_LOAD (CWE-502), YAML_UNSAFE (CWE-502), SUBPROCESS_SHELL (CWE-78)
- Go rules: TEXT_TEMPLATE_HTML (CWE-79), HTTP_NO_TIMEOUT (CWE-400)
- Infra checks: NO_LOCKFILE, ENV_NOT_GITIGNORED, DOCKERFILE_ROOT_USER
- Minified file detection (first line > 500 chars = auto-skip)
- semgrep_exclude_rules config for Semgrep false positives
- knip now required for JS/TS with auto-installation
- Auto-update fallback via GitHub Releases
- Dynamic rule count test (no more hardcoded numbers)

## v0.5.0

### SEO + Accessibility
- 3 WCAG 2.2 rules: IMG_NO_ALT, NO_HTML_LANG, FORM_NO_LABEL
- 5 SEO checks: robots.txt, sitemap, meta viewport, canonical, sensitive paths

## v0.4.0

### EU AI Act Compliance
- AI_OUTPUT_NO_LABEL, SYSTEM_PROMPT_CLIENT_EXPOSED, LLM_CALL_NO_AUDIT_LOG, LLM_NO_TOKEN_LIMIT

## v0.3.0

### GDPR + Interactive Init
- TRACKING_NO_CONSENT, PII_IN_LOCALSTORAGE, NO_COOKIE_BANNER, NO_PRIVACY_PAGE
- MISSING_REFERRER_POLICY, MISSING_PERMISSIONS_POLICY
- Interactive init with cliclack (profiles, mode, region)
- Profile-aware SECURITY_RULES.md and discipline files
- 16 LLM tools supported

## v0.2.0

### Cybersecurity Core + Profiles Architecture
- 7 new rules: UNPROTECTED_API_ROUTE, MATH_RANDOM_CRYPTO, JWT_NO_EXPIRY, SQL_INJECTION_CONCAT, PATH_TRAVERSAL_FS, ERROR_STACK_LEAK, WEAK_HASH_BCRYPT
- Profiles system (security, gdpr, ai-act, seo, a11y)
- Environment modes (development, production)

## v0.1.1

### Bug Fixes
- Fix EVAL_DYNAMIC false positive on "retrieval(" (word boundary)
- Fix cookie negation per-file (agnostic_negation field)
- Exclude bundle/ and *.min.js from scanning

## v0.1.0 (March 14, 2026)

### Initial Release
- 31 built-in YAML rules
- 3 external tools (Semgrep, Gitleaks, osv-scanner)
- Project analysis (tests, CI/CD, dead deps, console.log)
- Interactive init with LLM discipline files
- Git hooks (pre-commit, pre-push)
