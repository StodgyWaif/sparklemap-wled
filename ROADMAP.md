# SparkleMap Roadmap

Last updated: 2026-11-29  
Current release target: `0.5.0-beta.1`

SparkleMap has completed the single-view camera-to-WLED workflow needed for public beta. The roadmap below separates shipped beta capabilities from improvements that still require design and field testing.

## Completed for public beta

### Foundation and WLED control

- Static browser application and project website.
- WLED discovery by user-supplied address and API compatibility checks.
- Raw physical LED preparation, backup, map installation, reboot verification, and recovery guidance.
- Privacy, security, contribution, issue, and testing documentation.

### Camera scanning and map generation

- Sequential camera-assisted LED detection.
- Confidence review, collision warnings, stationary-artifact rejection, and session import/export.
- Regular and sparse logical maps with automatic size recommendations.
- WLED-compatible `ledmap.json` generation and installation.
- Horizontal, vertical, and diagonal physical validation patterns.

### Wrapped and partially occluded objects

- Experimental hidden-run inference using strand order and neighboring detections.
- Wrapped-object seam handling and bridge inference.
- Experimental spiral surface unwrap.
- Real-world validation on an 800-pixel tree, including thickness-1 line tests.

### Public beta hardening

- Consistent website navigation, favicon, app-to-site link, and beta warning language.
- Structured GitHub issue forms and Gitleaks workflow.
- Release checklist, troubleshooting guide, tree-scanning guide, and release notes.

## Public beta follow-up

These items may be delivered during the `0.5.x` beta series based on field reports:

- Improve diagnostic package export so a user can collect the scan, generated map, build, browser details, and redacted logs in one action.
- Refine automatic map-size recommendations using larger and more varied installations.
- Improve scan resilience when mobile browsers dim or lock the screen.
- Add clearer confidence overlays and optional local correction for isolated placement errors.
- Expand verified browser, WLED version, controller, pixel-count, and object-shape coverage.

## Future research

### Multi-view scanning

- Re-illuminate a recognizable subset of previously mapped LEDs in each additional view.
- Estimate camera alignment, stitch views, and flatten the combined surface into a WLED 2D map.
- Reject inconsistent alignments and preserve a recoverable single-view result.

### Geometry and inference

- Confidence-weighted reconstruction of hidden LEDs.
- Better conical, cylindrical, and irregular-surface models.
- Optional depth-aware reconstruction where supported by the device.
- Quantitative validation metrics comparing generated patterns with observed physical output.

### Ecosystem improvements

- Additional export targets where maintainable.
- Optional local-only integrations and reusable mapping profiles.
- Community-provided test fixtures and anonymized regression samples.

## Release principle

SparkleMap prioritizes a usable, accurate map with automatic detection, setup, error handling, inference, and sensible size recommendations. User questions should be reserved for object shape or installation details that cannot be inferred reliably and cheaply.
