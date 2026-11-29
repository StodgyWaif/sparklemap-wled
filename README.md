# SparkleMap

Camera-assisted 2D LED mapping for WLED installations. SparkleMap scans raw physical LEDs with a phone camera, recommends a regular or sparse logical map, installs `ledmap.json`, and validates the result.

> **Public beta warning:** SparkleMap can remove mapping files, change WLED configuration, and reboot the controller. Back up WLED configuration and presets first. Keep recovery packages private.

## Tested workflows

- 256 physical LEDs mapped as a complete 32 × 8 grid.
- 64 physical LEDs mapped as a sparse 17 × 23 surface with 327 gap cells.
- WLED 16.0.1 and 17.0.0-dev on the tested controllers.
- Android Chrome for camera scanning; Windows Chrome/Edge for import, generation, deployment, and validation.

## Guided workflow

1. Connect to WLED and verify raw-scan readiness.
2. Prepare WLED for scanning when an active map or logical count is present.
3. Scan with the camera or import an existing scan.
4. Review confidence and collision warnings.
5. Generate a recommended regular or sparse map.
6. Inspect, back up, prepare, install, reboot, and verify WLED.
7. Confirm a WLED-native 2D effect and run SparkleMap validation patterns.

Full instructions: [`docs/index.html`](docs/index.html).

- [Troubleshooting](docs/troubleshooting.html)
- [Tree and wrapped-object scanning](docs/tree-scanning.html)
- [0.5.0-beta.1 release notes](RELEASE-NOTES-0.5.0-beta.1.md)

## Privacy

Camera processing occurs in the browser. SparkleMap does not intentionally upload camera frames. Sessions use browser storage. Exports and recovery packages are downloaded to the user's device and may contain local addresses, installation geometry, WLED configuration, mappings, and presets.

## Development

The application uses browser-native HTML, CSS, and JavaScript and is deployed as a static site. The public beta source is prepared on `feature/phase-7-beta-hardening` for merge and tagging as `v0.5.0-beta.1`.

Before contributing, read [`CONTRIBUTING.md`](CONTRIBUTING.md), [`SECURITY.md`](SECURITY.md), and [`PHASE7_TEST_PLAN.md`](PHASE7_TEST_PLAN.md).

## Project relationship

SparkleMap is an independent open-source project designed for compatibility with WLED. It is not affiliated with or endorsed by the WLED project.

## License

MIT. See [`LICENSE`](LICENSE).
