# SparkleMap 0.5.0-beta.1 Release Audit

Audit date: 2026-11-29

## Scope

Static review of the Phase 7 branch archive, including website pages, the single-file application, project documentation, issue forms, security workflow, and release packaging.

## Changes completed

- Standardized the app title, visible badge, log message, internal `BUILD` constant, issue-template placeholder, and static cache keys on `0.5.0-beta.1`.
- Replaced the stale roadmap with shipped, beta-follow-up, and future-research sections.
- Added `docs/troubleshooting.html`.
- Added `docs/tree-scanning.html`.
- Added `RELEASE-NOTES-0.5.0-beta.1.md`.
- Updated the About page from pre-beta and undecided-branding language to public-beta status.
- Updated README, changelog, documentation hub, and Phase 7 release checklist.
- Removed obsolete `README-PHASE6.md` and the unused logo-concept sheet from release packaging.

## Automated checks completed

- ZIP input integrity test passed.
- All HTML files parsed without parser exceptions.
- Every root-relative `href` and `src` target resolves inside the static package.
- Every inline JavaScript block passes `node --check` syntax validation.
- No current app or site strings remain for RC4.13.1 or RC4.15.1.
- Source-tree pattern review found no embedded private-key blocks, authorization headers, or obvious committed credentials.

## Manual checks still required before GitHub prerelease

- Run the full browser/device matrix in `PHASE7_TEST_PLAN.md`, including the production HTTPS hostname and a real local WLED controller.
- Confirm GitHub secret scanning and push protection in repository settings; the archive cannot verify server-side settings.
- Confirm Cloudflare production and development access policies and deployment routing.
- Verify the newly added documentation pages visually on mobile and desktop after deployment.
- Merge the branch, create tag `v0.5.0-beta.1`, and publish it as a GitHub prerelease only after the remaining checklist items pass.

## Release decision

The revised archive is suitable as the beta release candidate source. Public release remains conditional on the manual hardware, browser, deployment, and repository-setting checks above.
