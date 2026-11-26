# Public release security and privacy review

Reviewed source snapshot: 0.5.0-beta.1-rc4.5.

## Findings

- No private keys, API keys, access tokens, authorization headers, credentials, personal email addresses, or organization-specific names were found in the release snapshot.
- Private IPv4 text appears only as generic examples/placeholders and local-device workflow concepts.
- Public links intentionally reference the StodgyWaif GitHub project, Buy Me a Coffee, and WLED documentation.
- Recovery packages may contain WLED configuration, presets, local addresses, and user-specific device information. They must not be committed or attached publicly without redaction.
- Scan/session exports may reveal installation geometry and local WLED addresses. Treat them as user data.

## Required repository controls

1. Enable GitHub secret scanning and push protection.
2. Add recovery packages, exported sessions, scans, maps, logs, `.env`, keys, and local test captures to `.gitignore` unless a fixture is deliberately reviewed and sanitized.
3. Review git history before public release; this snapshot review cannot detect secrets removed from the current tree.
4. Use GitHub private vulnerability reporting or the process in SECURITY.md for sensitive reports.
5. Redact local IP addresses, hostnames, Wi-Fi details, presets, and configuration backups from public issues.
