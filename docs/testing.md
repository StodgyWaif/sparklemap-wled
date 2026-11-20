## Phase 1C result

Linear individual-pixel addressing succeeded across the configured
256-LED range.

Tested indices:

- 0
- 1
- 31
- 32
- 33
- 255

Each request illuminated one distinct physical LED. WLED accepted
indices beyond the segment's reported horizontal length of 32,
demonstrating that the segment individual-pixel API can sequence the
entire 32 x 8 installation using linear indices 0 through 255.

State restoration passed after a clean test session.

A race condition was found in SparkleMap's browser-side failsafe:
the fixed 30-second timer could begin restoration while an individual
pixel command was still running. Manual and automatic restoration
could also begin concurrently. This will be corrected before merging
Phase 1C.


## Phase 1C: Physical pixel addressing and safe restoration

**Test date:** 2026-11-20

### Test environment

- Android 10
- Chrome 157
- WLED 17.0.0-dev
- ESP32
- 256 configured LEDs
- 32 x 8 WLED matrix
- SparkleMap build 0.0.3-phase1c.1
- Normal home Wi-Fi environment
- Camera active at 720 x 1280, 30 fps

### Physical addressing results

Linear segment-relative addressing succeeded across the complete
configured 256-LED range.

| Requested index | Result |
|---:|---|
| 0 | Expected individual pixel illuminated |
| 1 | Expected individual pixel illuminated |
| 2 | Expected individual pixel illuminated |
| 30 | Expected individual pixel illuminated |
| 31 | Expected individual pixel illuminated |
| 32 | Expected individual pixel illuminated |
| 33 | Expected individual pixel illuminated |
| 63 | Expected individual pixel illuminated |
| 64 | Expected individual pixel illuminated |
| 127 | Expected individual pixel illuminated |
| 128 | Expected individual pixel illuminated |
| 254 | Expected individual pixel illuminated |
| 255 | Expected individual pixel illuminated |

Each request illuminated exactly one expected physical LED. WLED
accepted linear indices beyond the segment's reported horizontal
length of 32, confirming that SparkleMap can sequence the entire
32 x 8 installation using indices 0 through 255.

### Safety and restoration results

- Renewable 30-second inactivity timer passed
- Five-minute maximum-session timer armed successfully
- Session remained active beyond 30 seconds while operations continued
- Inactivity timer reset after each completed pixel operation
- Automatic inactivity restoration activated once as expected
- Automatic restoration verification passed with zero differences
- Complete boundary sequence ran without premature restoration
- Manual restoration verification passed with zero differences
- No concurrent restoration operations occurred
- No pixel command completed after restoration
- Camera remained active throughout testing
- No WLED requests failed

### Conclusion

SparkleMap can safely control arbitrary physical LED indices through
WLED's existing JSON API while the smartphone camera remains active.

The existing WLED individual-pixel API is sufficient for the initial
sequential scanning implementation. Coordinate-based control or a
custom WLED usermod is not required for the first camera-detection
prototype.
