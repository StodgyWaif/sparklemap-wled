# SparkleMap Testing

This document records completed SparkleMap feasibility tests, test
environments, observed behavior, known limitations, and milestone
conclusions.

SparkleMap is currently in private development. These results apply
only to the devices, browsers, WLED builds, and network environments
listed below.

---

## Phase 1A: Browser camera and WLED connectivity

**Test date:** 2026-11-20

### Objective

Determine whether a publicly hosted HTTPS application can:

- Request and maintain access to a smartphone's rear camera
- Communicate directly with a local HTTP WLED controller
- Read WLED device information while the camera remains active
- Perform repeated WLED requests without interrupting the camera

### Test environment

- Android 10
- Chrome 157
- Linux armv81 browser platform
- WLED 17.0.0-dev
- ESP32
- 256 configured LEDs
- Normal home Wi-Fi environment
- SparkleMap hosted through Cloudflare Pages
- Cloudflare Access authentication enabled
- Secure HTTPS page origin
- Rear camera selected with `facingMode: environment`

### Camera results

The browser successfully selected and operated the rear-facing camera.

Observed camera settings included:

- Resolution: 720 x 1280
- Frame rate: 30 fps
- Facing mode: environment
- Exposure mode: continuous
- Focus mode: continuous
- White-balance mode: continuous
- ISO: 50
- Zoom: 1x

Reported camera capabilities included:

- Maximum resolution: 4608 x 3456
- Exposure compensation: -2 through +2
- Continuous and manual exposure modes
- ISO range: 50 through 3200
- Manual focus capability
- Manual white-balance capability
- Zoom range: 1x through 8x

The camera:

- Started successfully
- Stopped successfully
- Restarted successfully
- Remained active for at least five minutes
- Remained active without continuous screen interaction
- Remained active while repeated WLED requests were performed
- Did not crash or interrupt the browser session

### WLED connectivity results

SparkleMap successfully requested:

```text
http://<WLED-IP>/json/info