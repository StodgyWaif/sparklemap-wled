# SparkleMap Phase 7 beta hardening

Target: `0.5.0-beta.1`  
Branch: `feature/phase-7-beta-hardening`

## Verified release fixtures

### Regular matrix
- 256 physical LEDs
- 32 × 8 complete grid
- Camera scan, generation, recovery, automated deployment, byte verification, reboot, PixelForge, installed-map validation, and power-cycle persistence passed.

### Irregular sparse string
- 64 physical LEDs
- Recommended 17 × 23 sparse map
- 64 assigned, 327 empty, no missing/duplicate indices
- Maximum assignment error 0.663 cells; mean 0.367 cells
- WLED reporting 391 logical cells after deployment was correctly distinguished from 64 physical outputs
- Camera/import, generation, recovery, automated deployment, PixelForge, Center Marker, Mapped Shape Boundary, and installed-map validation passed.

## Failure and recovery results

Passed: invalid address handling, camera denial messaging, scan cancel and restoration, scan communication loss, malformed JSON rejection while preserving the previous scan, insufficient-dimension errors, deployment interruption and retry, session save/resume/export/import, raw-scan readiness, and preparation after an installed map.

## Final release checks

- [ ] Custom production domain configured with HTTPS.
- [ ] Camera, local WLED communication, and session persistence verified on the production origin.
- [ ] Full Git history scanned with Gitleaks; findings resolved or documented.
- [ ] GitHub secret scanning and push protection enabled.
- [ ] Issue forms verified after merge to the default branch.
- [ ] Android Chrome and Windows Chrome/Edge smoke tests pass.
- [x] Build identifier changed from RC to `0.5.0-beta.1`.
- [ ] Changelog date finalized, branch merged, tag `v0.5.0-beta.1` created, and GitHub prerelease published.
