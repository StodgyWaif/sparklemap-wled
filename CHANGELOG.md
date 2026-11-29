# Changelog

## 0.5.0-beta.1 - 2026-11-29

- Added dedicated troubleshooting and tree/wrapped-object scanning guidance.
- Standardized the public build identifier and beta branding across the site and app.
- Added public release notes and refreshed the project roadmap.

### Added
- Guided seven-step mapping workflow plus session management.
- Full-window camera scanning and import workflow.
- Automatic regular and sparse map-size recommendations.
- Recovery-first WLED preparation and automated `ledmap.json` deployment.
- Byte-for-byte installed-file verification and reboot monitoring.
- Raw-physical and installed-map validation modes.
- Center Marker and Mapped Shape Boundary patterns.
- Experimental logical-space spiral unwrap for partially occluded wrapped strands.
- Session save, resume, export, and import.
- Public-beta warnings, privacy guidance, and structured GitHub issue forms.

### Changed
- WLED logical-cell counts are distinguished from physical output counts.
- Thickness controls use meaningful levels.
- Camera scans skip the unnecessary import page after completion.
- User-facing network, permission, and recovery errors were clarified.

### Fixed
- Reject artifact-adjacent and severe strand-continuity anchor outliers before spiral inference, reducing stray validation pixels.
- Sparse-map deployment on WLED builds reporting logical cells.
- Center markers on sparse maps with an empty geometric center.
- Guided navigation numbering, bottom clearance, import controls, deployment progress, and task spinners.
