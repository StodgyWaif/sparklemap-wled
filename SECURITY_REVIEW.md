# Public release security and privacy review

## Snapshot review

The 0.5.0-beta.1 release-candidate source snapshot contains no known private keys, API keys, access tokens, authorization headers, passwords, personal email addresses, or hard-coded test-controller addresses. Snapshot review cannot detect secrets removed from current files but retained in Git history.

## Full-history procedure

Run from the repository root on `feature/phase-7-beta-hardening`:

```bash
git status
git branch --show-current
git fetch --all --tags --prune
git rev-parse --is-shallow-repository
```

If shallow, run `git fetch --unshallow`. Inspect tracked exports:

```bash
git ls-files | grep -Ei '(^|/)(\.env|cfg\.json|bkp\.cfg\.json|presets\.json)|recovery|session|scan|diagnostic|\.pem$|\.key$|\.p12$|\.pfx$'
```

Search current content:

```bash
git grep -n -i -E 'password|passwd|secret|token|api[_-]?key|client[_-]?secret|authorization|bearer|private[_-]?key'
git grep -n -i -E '192\.168\.|10\.[0-9]+\.|172\.(1[6-9]|2[0-9]|3[01])\.'
```

Run Gitleaks against full history:

```bash
gitleaks git . --redact --report-format json --report-path gitleaks-report.json
```

Do not commit the report. For each finding, identify whether it is a live credential, revoked credential, test value, or false positive. Revoke/rotate a real credential before removing it from source or rewriting history. Rescan after remediation.

Search historical names and files:

```bash
git log --all --name-only --pretty=format: | grep -Ei 'recovery|session|scan|diagnostic|cfg\.json|presets\.json|ledmap'
git log -p --all -G '192\.168\.'
```

Review `.github/workflows/` and Cloudflare Pages Preview/Production environment variables. Anything rendered into browser JavaScript is public.

## Repository controls after merge

Enable Issues, secret scanning, push protection, Dependabot alerts/security updates, private vulnerability reporting, and a `main` branch ruleset requiring pull requests. Verify issue forms only after `.github/ISSUE_TEMPLATE/` reaches the default branch.

## Sensitive data policy

Recovery packages, sessions, scans, diagnostics, WLED configuration, and presets may expose local addresses, geometry, and user configuration. Keep recovery packages private. Redact issue attachments.
