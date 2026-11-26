# Contributing to SparkleMap

## Before opening an issue

Use the guided workflow and review the documentation. Redact private IP addresses, hostnames, Wi-Fi information, presets, and configuration backups. Never attach an unredacted recovery package.

## Bug reports

Include SparkleMap build, WLED version, browser/OS/device, physical LED count, logical dimensions, layout mode, workflow stage, exact reproduction steps, expected result, actual result, and a redacted diagnostic log. A sanitized scan JSON and generated `ledmap.json` are useful when safe to share.

## Pull requests

- Branch from `main`.
- Keep recovery-first safeguards and explicit confirmations for WLED-changing actions.
- Test the 256-pixel regular fixture or equivalent and the 64-pixel sparse fixture or equivalent when mapping/deployment changes.
- Test failure and retry behavior.
- Update documentation and CHANGELOG.md.
- Do not commit exports, logs, recovery data, credentials, or private network details.
