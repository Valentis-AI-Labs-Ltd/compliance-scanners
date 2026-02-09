# Compliance Scanner Directives for Claude Code

A collection of copy-paste compliance scanning directives for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Each directive turns Claude into an obsessively thorough compliance auditor for a specific regulatory framework.

## What Are These?

These are markdown directive files that you paste into your Claude Code session (via `CLAUDE.md`, project settings, or directly in chat). Once loaded, Claude will scan your entire codebase for compliance violations, security gaps, and regulatory risks against the specified standard(s).

## Available Scanners

| Scanner | Standards Covered | Best For |
|---------|-------------------|----------|
| [HIPAA Compliance](scanners/HIPAA-COMPLIANCE-SCANNER.md) | HIPAA, HITRUST CSF, 21 CFR Part 11, HL7 FHIR | Healthcare apps handling PHI |
| [HIPAA + HITRUST](scanners/HIPAA-HITRUST-COMPLIANCE-SCANNER.md) | HIPAA (All 5 Rules), HITRUST CSF v11 (All 19 Domains) | End-to-end healthcare compliance |
| [HIPAA Quick Scan](scanners/HIPAA-QUICK-SCAN.md) | HIPAA | Fast reference card for common checks |
| [Government & Enterprise](scanners/GOV-ENTERPRISE-COMPLIANCE-SCANNER.md) | FedRAMP Rev 5, CMMC 2.0, NIST SP 800-53 Rev 5 | Federal/DoD contractors |
| [Multi-Standard Enterprise](scanners/MULTI-STANDARD-COMPLIANCE-SCANNER.md) | SOC 2, PCI DSS 4.0, ISO 27001:2022, CCPA/CPRA | Enterprise SaaS & fintech |
| [GDPR](scanners/GDPR-COMPLIANCE-SCANNER.md) | GDPR | Apps handling EU personal data |
| [AI Governance](scanners/AI-COMPLIANCE-SCANNER.md) | EU AI Act, NIST AI RMF 1.0, NYC Local Law 144 | AI/ML systems & pipelines |

## Quick Start

### Option 1: Direct paste

Copy the contents of any scanner file and paste it directly into your Claude Code chat.

### Option 2: Reference in CLAUDE.md

Add a scanner to your project's `CLAUDE.md` file:

```markdown
# Project Compliance

Follow the directive in scanners/HIPAA-COMPLIANCE-SCANNER.md when scanning for compliance.
```

### Option 3: One-shot scan

In Claude Code, run:

```
Scan this codebase for HIPAA compliance using the directive in scanners/HIPAA-COMPLIANCE-SCANNER.md
```

## What Gets Scanned

Each scanner checks for (varies by standard):

- **Secrets & credentials** - Hardcoded passwords, API keys, private keys
- **Data exposure** - PHI/PII/CUI in logs, variables, test fixtures, comments
- **Cryptographic weaknesses** - TLS 1.0/1.1, weak hashes (MD5/SHA1), missing encryption at rest
- **Injection vulnerabilities** - SQL injection, XSS, command injection
- **Access control gaps** - Missing MFA, weak session management, excessive permissions
- **Audit & logging** - Missing audit trails, insufficient log retention
- **Infrastructure misconfig** - Open S3 buckets, permissive security groups, missing WAF
- **Regulatory-specific controls** - BAAs, DPIAs, consent mechanisms, data retention policies

## Output Format

Each scanner produces a structured report with:

- Severity ratings (CRITICAL / HIGH / MEDIUM / LOW)
- Specific file and line references
- Relevant regulatory control mappings (e.g., HIPAA 164.312(a)(1))
- Remediation recommendations

## Disclaimer

> **These scanners are for guidance only and do not replace professional compliance audits.**
>
> Using these tools does **not** certify, register, or qualify you for compliance with any regulatory framework. AI can and does make mistakes - scan results may contain false positives, false negatives, or incomplete analysis. Always consult qualified compliance professionals, legal counsel, and certified auditors for actual compliance needs.
>
> See [DISCLAIMER.md](DISCLAIMER.md) for full details.

## Contributing

Contributions are welcome! If you've built a scanner for a standard not yet covered, feel free to open a PR.

## Credits

Created and maintained by **Jack Stephen** at **[Valentis AI Labs Ltd](https://github.com/Valentis-AI-Labs-Ltd)**.

## License

MIT - Free to use, modify, and distribute. See [LICENSE](LICENSE) for details.
