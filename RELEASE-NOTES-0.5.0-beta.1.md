# SparkleMap 0.5.0-beta.1

Release date: 2026-11-29  
Status: Public beta prerelease candidate

## What this release does

SparkleMap converts a camera scan of raw physical WLED addresses into a regular or sparse 2D `ledmap.json`, installs the map, and guides physical validation. Processing remains in the browser; camera frames are not intentionally uploaded.

## Highlights

- Guided WLED connection, raw-scan preparation, backup, installation, reboot verification, and recovery workflow.
- Camera-assisted sequential LED detection with confidence review and stationary-artifact rejection.
- Session import/export and interrupted-workflow recovery support.
- Automatic regular or sparse map-size recommendations.
- Collision warnings and logical-map preview.
- Experimental hidden-pixel inference, wrapped-object seam handling, and spiral surface unwrap.
- Horizontal, vertical, and 45-degree validation patterns with selectable thickness.
- Public website, privacy and security guidance, issue templates, and Gitleaks scanning.

## Validated configurations

- 256 physical LEDs mapped as a complete 32 × 8 grid.
- 64 physical LEDs mapped as a sparse 17 × 23 surface with 327 gap cells.
- An 800-pixel wrapped tree with substantial occlusion, validated with thickness-1 vertical, horizontal, and 45-degree patterns.
- WLED 16.0.1 and 17.0.0-dev on tested controllers.
- Android Chrome for camera scanning; Windows Chrome and Edge for import, generation, deployment, and validation.

## Known limitations

- Single-view scanning flattens depth and cannot directly observe rear or hidden LEDs.
- Inferred positions are approximate and must be physically validated.
- Browser mixed-content and local-network policies can block an HTTPS page from reaching an HTTP-only WLED controller.
- Camera reflections, motion, auto-exposure, bloom, and screen locking can reduce scan quality or interrupt work.
- Browser-side recovery cannot guarantee restoration after device, browser, network, or controller power failure.

## Before using the beta

1. Back up WLED configuration and presets.
2. Read `docs/index.html`, `docs/troubleshooting.html`, and, for wrapped installations, `docs/tree-scanning.html`.
3. Keep recovery packages private because they may contain local addresses, geometry, mappings, configuration, and presets.
4. Complete WLED-native and SparkleMap physical validation before relying on the map.

## Reporting problems

Use the GitHub issue forms. Include build `0.5.0-beta.1`, WLED version, browser/OS, LED count, geometry, reproduction steps, and a redacted diagnostic log. Never attach credentials or an unredacted recovery package publicly.
