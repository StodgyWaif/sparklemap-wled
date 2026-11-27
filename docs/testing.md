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

http://<WLED-IP>/json/info

The response correctly reported:

- Device name: WLED
- WLED version: 17.0.0-dev
- LED count: 256
- Architecture: ESP32

The first request was slower than subsequent requests, likely because of connection establishment or local-network permission handling.

Subsequent request times were generally within approximately:
62 ms to 243 ms

More than 40 consecutive read-only requests completed without failure while the rear camera remained active.

### Phase 1A conclusion

The hosted browser architecture passed its initial feasibility gate.

On the tested Android and Chrome environment, an HTTPS-hosted SparkleMap application can simultaneously:

  1. Operate the smartphone's rear camera
  2. Communicate directly with a local HTTP WLED controller
  3. Read WLED JSON API responses
  4. Maintain camera operation during repeated local-network requests

No camera image data was uploaded to the website.

---

## Phase 1B: WLED control and state restoration

**Test date:** 2026-11-20

### Objective

Determine whether SparkleMap can safely:

- Read and retain the current WLED state
- Enter a low-brightness test mode
- Set configured WLED segments to black
- Flash one individual LED
- Restore the previously saved WLED state
- Maintain smartphone camera operation during control requests

### Test environment

- Android 10
- Chrome 157
- WLED 17.0.0-dev
- ESP32
- 256 configured LEDs
- 32 x 8 WLED matrix
- One active WLED segment
- SparkleMap build 0.0.2-phase1b
- Normal home Wi-Fi environment
- Rear camera active at 720 x 1280, 30 fps

### Test procedure

The Phase 1B test performed the following operations:

  1. Read /json/info
  2. Read and save /json/state
  3. Enter test mode at global brightness 32
  4. Set the configured segment to solid black
  5. Flash LED index 0 of segment 0 in green
  6. Turn the tested LED black
  7. Restore the saved WLED state
  8. Repeat the sequence using the automated safety test

### Results

The saved state included:

- Global power state
- Global brightness
- Active preset
- Active playlist
- LED map selection
- Main segment
- Segment geometry
- Segment colors
- Segment brightness
- Effect
- Speed
- Intensity
- Palette
- Freeze state
- Orientation and mirror settings

The manual control sequence completed successfully:

- The WLED state was read and saved
- Test mode activated at brightness 32
- All configured LEDs became black
- Exactly one expected LED flashed green
- The LED returned to black
- The saved WLED state was restored
- The camera remained active

The automated safety sequence also completed successfully:

- Test mode activated
- LED 0 flashed green
- LED 0 returned to black
- Saved state restoration was requested
- No WLED requests failed

Observed state-changing request times were approximately:
132 ms to 348 ms

### Safety observations

Individual-pixel commands place the affected WLED segment into a frozen state. Restoring the complete saved state returned the segment to normal operation.

The browser-side 30-second failsafe was sufficient for the initial short control test. Later Phase 1C testing showed that a fixed 30-second total-session timer was not appropriate for longer manual tests and needed to be converted into a renewable inactivity timer.

A browser-side timer cannot restore WLED if:

- The browser process is terminated
- The phone loses power
- The phone loses network connectivity
- The operating system suspends the browser indefinitely

A production implementation should eventually use a WLED-side mapping session timeout or watchdog.

### Phase 1B conclusion

SparkleMap can:

- Capture the current WLED state
- Enter a controlled low-brightness test mode
- Address an individual LED
- Restore the original WLED state
- Keep the smartphone camera active throughout the process

The existing WLED JSON API is sufficient for initial control testing.

---

## Phase 1C: Physical pixel addressing and safe restoration

**Test date:** 2026-11-20

### Objective

Determine whether SparkleMap can:

- Address arbitrary physical LED indices across the full configured 256-LED installation
- Address indices beyond the reported horizontal segment length of 32
- Run a multi-index boundary sequence
- Keep the camera active during the sequence
- Renew its inactivity timeout as operations complete
- Prevent concurrent restoration operations
- Wait for active pixel operations before restoring WLED
- Verify that the restored WLED state matches the saved state

### Test environment

- Android 10
- Chrome 157
- Linux armv81 browser platform
- WLED 17.0.0-dev
- ESP32
- 256 configured LEDs
- 32 x 8 WLED matrix
- One active WLED segment
- SparkleMap build 0.0.3-phase1c.1
- Normal home Wi-Fi environment
- Camera active at 720 x 1280, 30 fps
- Secure Cloudflare Pages preview deployment

### WLED segment configuration

The saved WLED state reported one segment with:
```
{
  "id": 0,
  "start": 0,
  "stop": 32,
  "startY": 0,
  "stopY": 8,
  "len": 32
}
```
The WLED device separately reported 256 configured physical LEDs.

The test was designed to establish whether WLED would accept linear individual-pixel indices across the complete 0 through 255 range even though the segment reported a horizontal length of 32.

### Physical addressing results

Linear segment-relative addressing succeeded across the complete configured 256-LED range.
| Requested Index | Result |
| :--- | :---: |
| 0	| Expected individual pixel illuminated |
| 1	| Expected individual pixel illuminated |
| 2	| Expected individual pixel illuminated |
| 30	| Expected individual pixel illuminated |
| 31	| Expected individual pixel illuminated |
| 32	| Expected individual pixel illuminated |
| 33	| Expected individual pixel illuminated |
| 63	| Expected individual pixel illuminated |
| 64	| Expected individual pixel illuminated |
| 127	| Expected individual pixel illuminated |
| 128	| Expected individual pixel illuminated |
| 254	| Expected individual pixel illuminated |
| 255	| Expected individual pixel illuminated |

Each request illuminated exactly one expected physical LED.

WLED accepted indices beyond the segment's reported horizontal length of 32. This confirms that SparkleMap can sequence the entire 32 x 8 installation using linear indices from 0 through 255.

### Initial Phase 1C issue

The first Phase 1C build used a fixed 30-second timer measured from the time test mode started.

During a manual test, the timer expired while an individual-pixel operation was still running. Restoration began, but the pending pixel operation completed afterward and changed WLED again.

The first restoration verification detected:
```
Global brightness:
  Expected: 135
  Actual:   32

Segment freeze state:
  Expected: false
  Actual:   true
```
A second test also allowed manual restoration and automatic restoration to begin at nearly the same time.

This was identified as a SparkleMap restoration race condition rather than a WLED addressing failure.

### Phase 1C.1 corrective changes

Build 0.0.3-phase1c.1 introduced:

- A renewable 30-second inactivity timer
- A separate five-minute maximum session timer
- Timer renewal after every completed pixel operation
- Timer renewal while the user operates the pixel-selection controls
- Immediate disabling of pixel controls when restoration begins
- Cancellation of active address sequences before restoration
- Waiting for an active pixel flash to complete before restoration
- A single shared restoration promise
- Prevention of concurrent manual and automatic restoration
- Prevention of late pixel commands after restoration
- Post-restoration state verification

### Inactivity timer test

The test session remained active beyond 30 seconds while operations continued.

Test sequence:

  1. Enter test mode
  2. Wait approximately 20 seconds
  3. Flash LED 0
  4. Wait again
  5. Select and flash LED 255
  6. Restore manually

Results:

- LED 0 flashed correctly
- LED 255 flashed correctly
- Each completed operation renewed the inactivity timer
- No premature automatic restoration occurred
- Manual restoration passed verification
- Restoration found zero material differences

### Automatic inactivity restoration test

A new WLED state was saved and test mode was entered. No controls were used for 30 seconds.

Results:

- The inactivity failsafe activated once
- Automatic restoration completed
- Restoration verification passed
- Zero material differences were found
- No duplicate restoration occurred

Boundary sequence test

The complete boundary sequence was run:
```
0, 1, 2, 30, 31, 32, 33, 63, 64, 127, 128, 254, 255
```
Each LED was illuminated green for 700 milliseconds, followed by a 500-millisecond pause.

Results:

- Every requested index illuminated exactly one expected LED
- The inactivity timer renewed after every completed flash
- The entire sequence completed without premature restoration
- No WLED requests failed
- No pixel operation completed after restoration
- The camera remained active
- Manual restoration passed
- Restoration verification found zero material differences

### Safety and restoration results

- Renewable 30-second inactivity timer passed
- Five-minute maximum-session timer armed successfully
- Session remained active beyond 30 seconds while operations continued
- Inactivity timer reset after each completed pixel operation
- Automatic inactivity restoration activated once as expected
- Automatic restoration verification passed with zero differences
- Complete boundary sequence ran without premature restoration
- Manual restoration verification passed with zero differences
- Concurrent restoration operations were prevented
- Active pixel operations completed before restoration
- No pixel command completed after restoration
- Camera remained active throughout testing

### Phase 1C conclusion

SparkleMap can safely control arbitrary physical LED indices through WLED's existing JSON API while the smartphone camera remains active.

The existing WLED individual-pixel API is sufficient for the initial sequential-scanning implementation.

## Phase 2A.1: Tripod baseline with diffused matrix

**Test date:** 2026-11-21

### Environment

- Android 10
- Chrome 157
- WLED 17.0.0-dev
- ESP32
- 32 x 8 matrix behind diffusing plastic
- Phone mounted on tripod
- Approximate distance: 18 inches
- Medium household room lighting
- Two computer monitors active
- Three overhead LED bulbs
- LED index 127
- Green-signal threshold 40
- WLED test brightness 32
- Processing resolution 360 x 640
- Five frames averaged per capture

### Results

Four repeated scans selected the correct diffused LED region.

- Mean centroid: x=250.807, y=331.805
- Horizontal centroid range: 0.259 processing pixel
- Vertical centroid range: 0.082 processing pixel
- Maximum radial deviation from mean: 0.148 pixel
- Bounding-box width: 10–11 pixels
- Bounding-box height: 13 pixels
- Selected component area: 74–93 pixels
- Selected image area: 0.032–0.040%
- Peak green signal: 88–132
- Difference processing time: 33–89 ms
- All WLED restorations passed with zero differences

### Conclusion

Positive-green connected-component detection reliably isolated the
correct illuminated region through the diffuser when the camera was
stationary.

The diffuser did not prevent accurate localization. Centroid
repeatability was substantially better than one processing pixel.

The earlier inaccurate detections were primarily associated with
handheld camera movement and the original global absolute-difference
algorithm.

## Phase 2A.1: Bare-pixel strand tripod baseline

**Test date:** 2026-11-21

### Environment

- Android 10
- Chrome 157
- WLED 17.0.0-dev
- ESP32
- 800 individually addressable pixels
- Approximately 5 cm pixel spacing
- No diffuser
- Phone mounted on tripod
- Approximate phone-to-pixel distance: 14 inches
- Medium household room lighting
- Green-signal threshold: 40
- WLED test brightness: 32
- Tested physical LED index: 127
- Processing resolution: 360 x 640
- Five frames averaged per capture

### Results

Three repeated scans selected the correct bare pixel.

- Mean centroid: x=176.4123, y=367.0753
- Horizontal centroid range: 0.0316 processing pixel
- Vertical centroid range: 0.0370 processing pixel
- Maximum radial deviation from mean: 0.0277 pixel
- Bounding-box width: 9–10 pixels
- Bounding-box height: 11–12 pixels
- Selected component area: 59–60 pixels
- Selected image area: 0.0256–0.0260%
- Peak green signal: 153–156
- Eligible component count: 1 per scan
- Mean difference-processing time: 73 ms
- All WLED restorations passed with zero differences

### Comparison with diffused matrix

The bare pixel produced a smaller and stronger component than the
diffused matrix. Both installations produced highly repeatable
centroid coordinates using the same detector and settings.

No separate bare-pixel detection algorithm was required.

### Conclusion

Positive-green connected-component detection reliably localized an
uncovered addressable pixel under medium household lighting.

The detector now has a successful stationary-camera baseline for both
diffused matrix LEDs and bare pixel strands.
Coordinate-based control or a custom WLED usermod is not required for the first camera-detection prototype.

A WLED-side mapping-session timeout remains desirable for a later production version because browser-side timers cannot protect against browser termination, device shutdown, or complete network loss.
No WLED requests failed

## Phase 2A.1: Handheld diffused-matrix comparison

**Test date:** 2026-11-21

### Environment

- Android 10
- Chrome 157
- WLED 17.0.0-dev
- ESP32
- 32 x 8 matrix behind diffusing plastic
- Phone held by hand
- Approximate distance: 17 inches
- Medium household room lighting
- LED index 127
- Green-signal threshold 40
- WLED test brightness 32
- Processing resolution 360 x 640
- Five frames averaged per capture

### Results

The detector selected the correct illuminated region during all three
handheld runs.

- Mean centroid: x=262.754, y=254.913
- Horizontal centroid range: 4.359 processing pixels
- Vertical centroid range: 6.223 processing pixels
- Maximum radial deviation from mean: 3.715 pixels
- Bounding-box width: 12–14 pixels
- Bounding-box height: 17–21 pixels
- Selected component area: 109–136 pixels
- Selected image area: 0.047–0.059%
- Candidate pixels: 123–530
- Eligible components: 2–38
- All WLED restorations passed with zero differences

### Comparison with tripod baseline

The tripod centroid varied by less than 0.3 processing pixel
horizontally and less than 0.1 pixel vertically.

The handheld centroid varied by approximately 4.4 pixels horizontally
and 6.2 pixels vertically. Handheld movement also created many
additional green-signal components along high-contrast scene edges.

The component scorer still selected the actual LED in all three test
runs.

### Conclusion

Individual LED identification remained successful while handheld, but
the resulting coordinates were not stationary.

The initial complete scanning workflow should require or strongly

## Phase 2B: Short multi-LED scan

**Test date:** 2026-11-21

### Environment

- Android 10
- Chrome 157
- WLED 17.0.0-dev
- ESP32
- 256 configured LEDs
- 32 x 8 matrix behind diffusing plastic
- Phone mounted on tripod
- Medium household room lighting
- Processing resolution: 360 x 640
- Green-signal threshold: 40
- Test brightness: 32
- SparkleMap build: 0.0.5-phase2b

### Tested indices

```text
0, 31, 32, 63, 64, 95, 127, 128, 191, 255
recommend a tripod or stable phone support.

Future handheld scanning should use frame registration or periodically
illuminated reference LEDs to transform detections into a common
coordinate system.
```

## Phase 2C: Expanded spatial scan

**Test date:** 2026-11-21

### Environment

- Android 10
- Chrome 157
- WLED 17.0.0-dev
- ESP32
- 256 configured LEDs
- 32 x 8 matrix behind diffusing plastic
- Phone mounted on tripod
- Medium household room lighting
- Processing resolution: 360 x 640
- Green-signal threshold: 40
- Test brightness: 32
- SparkleMap build: 0.0.6-phase2c

### Scan pattern

The scan sampled four physical columns across each of eight rows:

```text
0, 8, 16, 24,
32, 40, 48, 56,
64, 72, 80, 88,
96, 104, 112, 120,
128, 136, 144, 152,
160, 168, 176, 184,
192, 200, 208, 216,
224, 232, 240, 248
```

## Phase 2C.1: Scan-speed and confidence benchmark

**Test date:** 2026-11-21

### Environment

- Android 10
- Chrome 157
- WLED 17.0.0-dev
- ESP32
- 256 configured LEDs
- 32 x 8 matrix behind diffusing plastic
- Phone mounted on tripod
- Green-signal threshold: 40
- Test brightness: 32
- Processing resolution: 360 x 640
- SparkleMap build: 0.0.6-phase2c.1

### Balanced profile

Configuration:

- Illuminated frames: 2
- LED settling delay: 150 ms
- Inter-LED pause: 50 ms

Results:

- Requested LEDs: 32
- Successful detections: 32
- High-confidence detections: 32
- Warnings: 0
- Minimum point separation: 2.822 pixels
- Suspected duplicate positions: 0
- Total duration: 24.67 seconds
- Average time per LED: 770.94 ms
- Restoration verification: passed
- Material restoration differences: 0

### Fast profile

Configuration:

- Illuminated frames: 1
- LED settling delay: 75 ms
- Inter-LED pause: 20 ms

Results:

- Requested LEDs: 32
- Successful detections: 32
- High-confidence detections: 32
- Warnings: 0
- Minimum point separation: 2.639 pixels
- Suspected duplicate positions: 0
- Total duration: 18.94 seconds
- Average time per LED: 591.94 ms
- Restoration verification: passed
- Material restoration differences: 0

### Comparison

The Fast profile reduced scan duration by approximately 23% compared
with Balanced and approximately 50% compared with the initial Phase 2C
configuration.

No loss of detection accuracy or confidence was observed. The overlay
retained the expected four-column by eight-row spatial pattern.

Component-dominance confidence scoring correctly classified all 32
detections as high confidence.

### Projected full-scan duration

Using the measured Fast-profile average:

- 256 LEDs: approximately 2 minutes 32 seconds
- 500 LEDs: approximately 4 minutes 56 seconds
- 800 LEDs: approximately 7 minutes 54 seconds

HTTP LED-on and LED-off requests now represent the largest portion of
the remaining scan time.

### Conclusion

The Fast sequential profile is suitable for the first full-range scan
test on this installation.

Future optimization should combine the previous LED-off and next
LED-on state changes into one WLED request.

Simultaneous RGB scanning remains a promising later optimization, but
sequential green scanning should remain the compatibility baseline.

## Phase 2D: Full 256-LED sequential scan

**Test date:** 2026-11-21

### Environment

- Android 10
- Chrome 157
- WLED 17.0.0-dev
- ESP32
- 256 configured LEDs
- 32 x 8 matrix behind diffusing plastic
- Phone mounted on tripod
- Processing resolution: 360 x 640
- Green-signal threshold: 40
- Test brightness: 32
- Illuminated frames per LED: 1
- LED settling delay: 75 ms
- Inter-LED pause: 20 ms
- SparkleMap build: 0.0.7-phase2d

### Cancellation test

The first scan was intentionally cancelled after six completed LEDs.

Results:

- Requested range: 0–255
- Completed before cancellation: 6
- Successful detections: 6
- High-confidence detections: 6
- Warnings: 0
- Restoration verification: passed
- Material restoration differences: 0

Cancellation occurred after the active LED operation, and WLED
returned to its saved state.

### Full-scan results

- Requested LEDs: 256
- Completed LEDs: 256
- Successful detections: 256
- High-confidence detections: 256
- Warnings or failures: 0
- Total duration: 153.09 seconds
- Average time per LED: 598.0 ms
- Restoration verification: passed
- Material restoration differences: 0
- Camera interruptions: 0
- WLED request failures: 0

The dots-only overlay formed a complete 32 x 8 point field over the
physical matrix. No obvious points were missing, misplaced outside the
matrix, or assigned to background objects.

### Close point-pair warning

One close pair was reported:

```text
LED 79 and LED 80
Distance: 1.984 processing pixels
```

## Phase 2E: Single-request LED transitions

**Test date:** 2026-11-21

### Environment

- Android 10
- Chrome 157
- WLED 17.0.0-dev
- ESP32
- 256 configured LEDs
- 32 x 8 matrix behind diffusing plastic
- Phone mounted on tripod
- Processing resolution: 360 x 640
- Green-signal threshold: 40
- Test brightness: 32
- One camera frame per illuminated LED
- LED settling delay: 75 ms
- Inter-LED pause: 0 ms
- SparkleMap build: 0.0.8-phase2e

### Transition method

Phase 2E combined two state changes into one WLED request:

### Phase 2E.1 repeatability observation

Two additional full scans completed with successful WLED restoration
and average scan rates of 332–343 ms per LED.

All 256 LEDs produced detections, but confidence varied:

- Scan 1: 188 high confidence, 68 medium confidence
- Scan 2: 152 high confidence, 104 medium confidence

Most medium detections had strong component dominance but peak green
signals below the provisional high-confidence threshold of 85.

The second scan also assigned nearly identical coordinates to adjacent
pairs:

- LEDs 22 and 23: 0.030 processing pixel apart
- LEDs 181 and 182: 0.064 processing pixel apart

These separations are too small to represent distinct physical LEDs.
Physical adjacency should not automatically exempt nearly identical
coordinates from duplicate detection.

The next revision will refresh the dark reference periodically and
retry questionable detections using conservative capture settings.

## Phase 2E.2: Raw physical scan and generated-map validation

**Test date:** 2026-11-22

### Physical installation

- Four 8 x 8 LED panels
- Total LEDs: 256
- Physical display dimensions: 32 x 8
- Panels arranged physically from right to left
- Each panel begins at its bottom-right pixel
- Each panel occupies 64 consecutive physical indices

### Raw scan preparation

WLED was temporarily configured as a one-dimensional strip so that
SparkleMap addressed raw physical LED indices without an existing 2D
panel transformation.

### Raw scan results

- Requested LEDs: 256
- Completed LEDs: 256
- Initial high-confidence detections: 246
- Retried detections: 10
- Corrected by retry: 10
- Final high-confidence detections: 256
- Unresolved detections: 0
- Minimum point separation: 1.877 pixels
- Close point pairs: 0
- Total duration: 93.383 seconds
- Average time per LED: 364.78 ms
- Restoration verification: passed
- Material restoration differences: 0

### Generated physical map

The raw scan recovered the physical arrangement of all four boards.

The generated 32 x 8 map placed the panels in visual left-to-right
order while translating each logical position to its raw physical LED
index.

### Successful WLED installation procedure

1. Open Config > 2D Configuration.
2. Set Strip or panel to 2D Matrix.
3. Configure one panel only: Panel 0.
4. Set 1st LED to Top Left.
5. Set Orientation to Horizontal.
6. Disable Serpentine.
7. Set dimensions to 32 x 8.
8. Leave both offsets at zero.
9. Under Gap File, choose the generated map file and upload it.
10. Click Save.

### Validation

PixelForge scrolling text displayed TEST in the correct position and
orientation after the generated map was installed.

The earlier identity map failed because the scan had been performed
while WLED's existing four-panel 2D transformation was active. The raw
1D scan produced the correct non-identity map.

### Conclusion

SparkleMap successfully converted raw physical LED indices into a
working WLED 2D map.

This validates the core project objective:

raw physical LED index
→ camera coordinate
→ logical 2D position
→ generated WLED map
→ correctly rendered 2D content

## Phase 3: Scan-to-map generation

**Test date:** 2026-11-22

### Input

- Raw physical-index scan from SparkleMap Phase 2E.2
- Physical LEDs: 256
- Logical dimensions: 32 x 8
- Rotation: 0 degrees
- Horizontal mirroring: disabled
- Vertical mirroring: disabled

### Results

- Imported detections: 256
- Assigned physical indices: 256
- Missing physical indices: 0
- Duplicate physical indices: 0
- Logical rows: 8
- Physical indices per row: 32
- Map validation: passed
- Downloaded filename: ledmap.json

The generator corrected the camera's perspective-related row skew,
identified eight complete logical rows, sorted each row from visual
left to right, and produced the same logical-to-physical arrangement
as the previously validated map.

### WLED validation

The generated file was uploaded through WLED's Gap File control using:

- Strip or panel: 2D Matrix
- Panel count: 1
- Panel: Panel 0
- First LED: Top Left
- Orientation: Horizontal
- Serpentine: disabled
- Dimensions: 32 x 8
- Offsets: 0

PixelForge displayed scrolling text in the correct position and
orientation.

### Conclusion

SparkleMap successfully converted an exported raw physical scan into a
validated and functional WLED ledmap.json file without requiring
manual map construction.

## Phase 3.1: Sparse logical map

**Test date:** 2026-11-22

### Input

- Raw physical-index detections: 256
- Physical LED count: 256
- Layout mode: Sparse surface with empty cells
- Logical dimensions: 40 x 10
- Logical cells: 400
- Expected empty cells: 144
- Rotation: 0 degrees
- Horizontal mirroring: disabled
- Vertical mirroring: disabled
- SparkleMap build: 0.1.1-phase3.1

### Generation results

- Assigned physical indices: 256
- Empty logical cells: 144
- Missing physical indices: 0
- Duplicate physical indices: 0
- Map validation: passed
- Downloaded filename: ledmap.json

Every physical LED index appeared exactly once. Unused logical cells
were represented by -1 entries.

### WLED configuration

The physical LED count remained 256.

WLED was configured with:

- Strip or panel: 2D Matrix
- Panel count: 1
- First LED: Top Left
- Orientation: Horizontal
- Serpentine: disabled
- Logical dimensions: 40 x 10
- Offsets: 0

The generated map was uploaded through the Gap File control.

### Validation

WLED accepted the 400-cell logical map while continuing to control only
256 physical LEDs.

Spatial presets behaved normally. PixelForge scrolling text also
displayed normally despite the 144 empty logical cells.

### Conclusion

SparkleMap successfully generated and deployed a sparse WLED map whose
logical dimensions exceeded the physical LED count.

WLED correctly ignored -1 cells while preserving spatial effects and
text rendering.

### Partial physical-output mapping limitation

A sparse 24 x 16 map was generated from physical indices 0 through 63
of an 800-pixel output.

The map contained:

- Logical cells: 384
- Mapped physical indices: 64
- Empty cells: 320
- Physical-index range: 0–63
- Missing scanned indices: 0
- Duplicate scanned indices: 0

Despite containing no references above index 63, physical LEDs beyond
63 continued to receive effect output while WLED remained configured
for 800 LEDs.

Padding the map to 800 entries with trailing -1 values did not prevent
outputs above index 63 from lighting.

For the 64-pixel fixture, the WLED output length must therefore be
temporarily changed from 800 to 64.

SparkleMap should treat complete physical-output coverage as a
deployment requirement:

configured physical LED count = scanned physical LED count

Partial scans may be used for detection and map-preview testing, but a
deployable ledmap should require scanning the complete configured
physical output.

## Phase 3B: Irregular sparse-surface mapping

**Test date:** 2026-11-22

### Physical installation

- Addressable pixel string
- Tested physical pixels: 64
- Physical output length during deployment: 64
- Pixels arranged in three irregular loops on a flat surface
- Pixel spacing: approximately 5 cm
- Camera mounted above the complete arrangement
- Physical indices scanned in raw one-dimensional mode

### Logical map

- Layout mode: Sparse surface with empty cells
- Logical dimensions: 24 x 16
- Logical cells: 384
- Assigned physical indices: 64
- Empty logical cells: 320
- Missing physical indices: 0
- Duplicate physical indices: 0
- Rotation: 0 degrees
- Horizontal mirroring: disabled
- Vertical mirroring: disabled

### Sparse-geometry correction

The original sparse algorithm applied matrix-style row-skew correction
and stretched the camera X and Y dimensions independently.

Those operations distorted the irregular physical shape.

Phase 3.3 changed sparse generation to:

- Preserve unmodified camera geometry
- Use one uniform scale for both axes
- Preserve the physical aspect ratio
- Center the mapped installation in the logical canvas
- Assign each physical LED to a unique nearest logical cell

Regular-grid row-skew correction remains available only for complete
rectangular matrices.

### Static-line validator correction

The original validator sent logical cell numbers directly to WLED's
individual-pixel API. This bypassed the generated logical-to-physical
map.

The corrected validator translates:

logical cell
→ generated map entry
→ raw physical LED index

Gap cells containing -1 are ignored.

### Validation

Static logical lines were tested at:

- 0 degrees
- 45 degrees
- 90 degrees
- Multiple line positions
- Multiple line thicknesses

The illuminated physical LEDs corresponded to the mapped points
intersected by the logical line preview.

Increasing line thickness selected nearby mapped pixels predictably.
Changing line position moved the physical selection across the
installation. No unconfigured physical pixels illuminated.

### Conclusion

SparkleMap successfully mapped an irregularly arranged physical pixel
string into a sparse WLED 2D logical space.

The resulting map preserved the recognizable physical arrangement and
supported predictable spatial selection through horizontal, vertical,
and diagonal logical lines.

This validates SparkleMap's primary intended use case.

## Phase 4: Integrated mapping workflow

**Test date:** 2026-11-23

### Build

```text
0.2.2-phase4.2.2
```
### Tested workflow

The integrated application successfully completed:

  1. WLED connection and runtime LED-count verification
  2. Raw physical-index camera scan
  3. Periodic dark-reference refresh
  4. Targeted detection retries
  5. WLED state restoration
  6. Sparse logical-map generation
  7. Dynamic WLED installation instructions
  8. ledmap.json download
  9. WLED 2D configuration access
  10. Live physical validation
  11. Final saved-state restoration

### Map generation

The tested irregular installation used:

- Physical LEDs: 64
- Logical dimensions: 24 x 16
- Logical cells: 384
- Mapped cells: 64
- Empty cells: 320
- Layout mode: sparse surface
- Aspect ratio: preserved
- Rotation: 0 degrees
- Mirroring: disabled

The generated map contained each physical index exactly once and used -1 for empty logical cells.

### Deployment guidance

The application displayed the exact WLED configuration values in a responsive label/value layout.

The installation section also provided a direct link to WLED's 2D configuration page.

### Live validation

The following validation patterns operated successfully:

- Static line
- Center point
- Horizontal divider
- Vertical divider
- Center cross
- Circle
- Square
- Logical canvas outline
- All mapped pixels

Live preview updated WLED after changes to:

- Pattern
- Rotation
- Position
- Thickness
- Pattern size
- Color

Changing patterns reset the controls to appropriate defaults.

The physical LEDs selected by each pattern corresponded to the mapped logical cells shown in the browser preview.

### Scaling observation

Pattern controls must remain practical for installations larger and denser than the 64-pixel test fixture.

Future versions should support:

- Relative pattern thickness based on logical dimensions
- Optional cell-based thickness
- Pattern size expressed as a percentage
- Normalized center X and center Y controls
- Adaptive live-preview request timing
- Changed-pixel-only WLED updates
- Manual-send mode for very large installations

### Conclusion

Phase 4 successfully combined scanning, map generation, deployment instructions, and physical validation into one browser-based workflow.

The primary SparkleMap workflow is now functionally proven.

## Phase 5: Production UX and session workflow

**Test date:** 2026-11-23

### Build

```text
0.3.0-phase5
```
### Test environment

- Android Chrome
- Phone accessed through Windows Phone Link
- Cloudflare Pages preview deployment
- WLED 17.0.0-dev
- ESP32 controller
- Physical test fixture: 64 addressable pixels
- Logical map dimensions: 24 x 16
- Layout type: sparse irregular surface
- Browser-based HTTP communication with WLED

### Session management

Phase 5 added:

- Save session to browser storage
- Resume previous session
- Export session JSON
- Import session JSON
- Start over and clear browser session
- Automatic session saving after scanning
- Automatic session saving after map generation

The saved session includes:

- WLED address
- Raw scan data and centroids
- Generated map
- Logical dimensions
- Layout mode
- Rotation and mirroring
- Validation-pattern settings
- Physical-validation confirmation

Camera video and captured camera frames are not stored.

### Session test results

Session save and resume worked when the application remained on the same website origin.

A session saved on one Cloudflare preview deployment could not be restored from another deployment URL.

Example preview origins:
```text
https://d21ade7a.sparklemap-wled.pages.dev/
https://491cd7ab.sparklemap-wled.pages.dev/
```
The second preview displayed:
```
No saved session exists on this device
```
This is expected because browser localStorage is isolated by origin. Each Cloudflare deployment hostname receives separate browser storage.

Portable session transfer remains available through:
```
Export session
Import session
```
The final production address will remain stable, so locally saved sessions should persist across normal production updates as long as the hostname and browser profile do not change.

### Detection review

Phase 5 added a detection-review section showing:

- Non-high-confidence detections
- Centroid collisions below 0.5 processing pixel
- Advisory optical-quality warnings
- Geometric conditions requiring review

The deliberately irregular test fixture contained pixels pointing in different directions and producing uneven direct light and reflections.

Optical confidence is therefore treated as advisory when:

- Every physical index is assigned exactly once
- No centroid collision is present
- The generated geometry is plausible
- Physical validation patterns match the logical preview

Centroid collisions below 0.5 processing pixel remain blocking issues.

### Scalable validation controls

Phase 5 added:

- Relative thickness based on logical-map dimensions
- Optional thickness measured in logical cells
- Center X control
- Center Y control
- Pattern size expressed as a percentage
- Adaptive live-preview timing
- Changed-pixel-only WLED updates

Adaptive live-preview delays are:

| Mapped physical LEDs	| Delay |
| :--- | :---: |
| 1–256	| 125 ms |
| 257–800	| 225 ms |
| 801–2,000	| 400 ms |
| More than 2,000	| 650 ms |

Changed-pixel-only updates transmit commands only for:

- Newly selected physical LEDs
- Previously selected LEDs that must turn off
- Physical LEDs whose color changed

This reduces HTTP request payloads for larger installations.

### Validation controls tested

The following controls and patterns remained functional:

- Static line
- Center point
- Horizontal divider
- Vertical divider
- Center cross
- Circle
- Square
- Logical canvas outline
- All mapped pixels
- Pattern thickness
- Pattern size
- Center X
- Center Y
- Signed rotation
- Position
- Color
- Live preview
- Manual send
- Clear mapped LEDs
- Restore saved WLED state

### Phase 5 result

Phase 5 successfully added production-oriented session handling, detection review, scalable validation controls, and reduced live-update traffic.

The only session limitation found was expected browser-origin isolation across different Cloudflare preview deployment hostnames. Export and Import Session provide a reliable transfer method during preview testing.

## Phase 5.1: Relative validation-pattern thickness correction

**Test date:** 2026-11-23

### Build
```text
0.3.1-phase5.1
```
### Problem

The initial relative-thickness implementation could calculate a value below one logical cell.

For the tested 24 x 16 logical map:

```
Shorter dimension: 16 cells
Relative thickness: 5%
Calculated thickness: 0.8 cell
```
A fractional thickness below one cell could fail to intersect any integer logical-cell centers. In that condition, no physical LEDs were selected.

### Correction

Relative thickness is now calculated as:
```
min(width, height) x percentage / 100
```
The result is clamped to a minimum of:
```
1 logical cell
```
Examples for a 24 x 16 map:

| Relative setting	| Raw result	| Applied thickness	|
| :--- | :---: | :---: |
| 1%	| 0.16 cell	| 1 cell	|
| 5%	| 0.80 cell	| 1 cell	|
| 10%	| 1.60 cells	| 1.60 cells	|
| 25%	| 4.00 cells	| 4.00 cells	|

### Regression results

The relative-thickness mode successfully illuminated mapped physical pixels after the correction.

Diagnostics reported:
```
thicknessUnit: relative
thicknessControl: 5
effectiveThicknessCells: 1
```

The corrected relative mode was tested with:

- Static line
- Horizontal divider
- Vertical divider
- Center cross
- Circle
- Pattern-size changes
- Signed line rotation
- Live preview

Representative results included:

```
Pattern: line
Relative thickness: 5%
Effective thickness: 1 logical cell
Physical LEDs selected: 10
```
```
Pattern: horizontal divider
Relative thickness: 5%
Effective thickness: 1 logical cell
Physical LEDs selected: 10
```
```
Pattern: vertical divider
Relative thickness: 5%
Effective thickness: 1 logical cell
Physical LEDs selected: 6
```
```
Pattern: center cross
Relative thickness: 5%
Effective thickness: 1 logical cell
Physical LEDs selected: 19
```
Circle validation responded to changes in:

- Center X
- Center Y
- Pattern size
- Relative thickness

The selected physical indices changed predictably as the circle moved or changed size.

### Session-origin observation

The Phase 5.1 application correctly saved sessions on the current Cloudflare preview origin.

Sessions did not automatically transfer to another hashed Cloudflare preview deployment because each preview hostname has separate browser storage.

This is accepted as a preview-testing limitation.

Users should use:
```
Export session
Import session
```
when moving between preview deployment addresses.

### Conclusion

Phase 5.1 corrected relative validation thickness by enforcing a minimum effective thickness of one logical cell.

Relative and cell-based thickness modes now both produce visible physical output. Live pattern validation, center controls, pattern-size controls, and changed-pixel-only updates continued working as expected.

## Phase 6: Website, documentation, and branding

**Test date:** 2026-11-23

### Website structure

The SparkleMap project was reorganized into:

```text
/
├── index.html
├── about/
├── app/
├── docs/
├── support/
├── privacy/
└── assets/
```
The browser application moved from the site root to:
```
/app/
```
The root now contains the public project landing page.

### Pages tested

The following routes loaded successfully:
```
/
 /about/
 /app/
 /docs/
 /support/
 /privacy/
```
Navigation links between the pages operated correctly.

### Application regression

The SparkleMap application continued functioning from /app/.

Moving the application to a different path did not change the website origin. Browser localStorage remains shared across paths on the same origin.

The following Phase 5 functionality remained available:

- WLED connection
- Camera scanning
- Session save and resume
- Session export and import
- Regular and sparse map generation
- ledmap.json download
- Dynamic WLED installation instructions
- Live validation patterns
- Relative and cell-based thickness
- Pattern center and size controls
- Changed-pixel-only updates

### Public website content

The website includes:

- Project landing page
- About page
- SparkleMap application
- Documentation hub
- GitHub links
- Support and donation page
- Privacy page

GitHub repository:
```
https://github.com/StodgyWaif/sparklemap-wled
```
Support link:
```
https://buymeacoffee.com/stodgywaif
```
Project attribution:
```
StodgyWaif
```

License

The project uses the MIT License with:
```
Copyright (c) 2026 StodgyWaif
```

### Privacy documentation

The website explains that:

- Camera frames are processed locally in the browser
- Camera frames are not uploaded by SparkleMap
- Session data is stored in browser storage
- Browser storage is isolated by website origin
- WLED requests are sent directly from the browser to the supplied device address on the local network

### Branding

An initial SparkleMap logo and favicon were added.

The current mark represents irregular LED points transforming into an organized logical grid.

Additional logo concepts remain available for final branding review before the public beta announcement.

### Conclusion

The Phase 6 website and documentation package passed route, navigation, mobile-layout, and application-regression testing.

SparkleMap now has a public project website suitable for beta release preparation.

## Phase 7: regular-matrix deployment result

The correct custom-map deployment procedure was established.

WLED must first be configured as a raw 1D Strip. Any existing
ledmap.json and 2d-gaps.json files must be removed.

The generated logical-to-physical map is then uploaded directly through
/edit as ledmap.json. Its width and height fields establish the WLED
logical 2D coordinate space.

After reboot, WLED reported:

- Physical LED count: 256
- Logical matrix width: 32
- Logical matrix height: 8
- Active map ID: 0
- Logical segment: X 0–32, Y 0–8

PixelForge scrolling text displayed correctly after reboot and after a
complete power cycle.

Configuring a native WLED panel at the same time as ledmap.json caused
mapping interference. Uploading the file through Gap File created
2d-gaps.json and did not provide the required deployment behavior.

Result:

- Raw camera scan: passed
- Map generation: passed
- Direct ledmap.json deployment: passed
- WLED native effect validation: passed
- Reboot persistence: passed
- Power-cycle persistence: passed

### WLED filesystem capability test

SparkleMap successfully accessed the WLED filesystem from a Cloudflare
Pages preview deployment.

The test completed:

- File listing: passed
- Test-file upload: passed
- Filename verification: passed
- File read-back: passed
- Exact content comparison: passed
- File deletion: passed
- Deletion confirmation: passed

The temporary file was named:

sparklemap-capability-test.json

The test did not alter cfg.json, presets.json, ledmap.json, or
2d-gaps.json.

Conclusion:

Automated ledmap backup, upload, verification, and cleanup are feasible
in the tested browser and WLED environment. A guided manual fallback
will remain necessary for browsers or WLED devices that block these
operations.

### RC2 automated WLED map installation

**Test date:** 2026-11-24

The SparkleMap WLED filesystem capability test previously confirmed
that the browser could list, upload, read, compare, and delete files
on the WLED filesystem.

The RC2 installer then tested the complete map-file installation
workflow.

#### Required preparation

An existing ledmap.json must be deleted before WLED can be reliably
changed back to 1D Strip mode.

The verified preparation sequence was:

1. Back up the current WLED configuration and mapping files.
2. Delete ledmap.json.
3. Delete stale 2d-gaps.json, if present.
4. Set WLED 2D Configuration to 1D Strip.
5. Save the configuration.
6. Reboot WLED.

#### Automated installation results

- WLED version: 16.0.1
- Physical LED count: 256
- Generated logical dimensions: 32 x 8
- Mapped physical indices: 256
- Existing mapping files before installation: none
- Recovery package creation: passed
- Stale mapping-file removal: passed
- ledmap.json upload: passed
- Installed-file byte comparison: passed
- WLED reboot: passed
- WLED reconnection: passed
- Logical matrix verification: 32 x 8
- Active map verification: map 0
- WLED-native PixelForge validation: passed

The generated ledmap remained functional after WLED reboot.

#### Confirmed deployment workflow

The correct custom-map deployment workflow is:

raw 1D WLED output
→ upload generated ledmap.json through /edit
→ reboot WLED
→ verify logical dimensions
→ run a WLED-native 2D validation pattern

The generated map must not be uploaded through the Gap File control.
Gap File creates 2d-gaps.json and is not the SparkleMap deployment
mechanism.

#### Conclusion

Automated backup, mapping-file removal, ledmap.json installation,
read-back verification, reboot monitoring, and logical-dimension
verification are feasible from the hosted SparkleMap application.

For beta, changing WLED to 1D Strip remains a guided manual checkpoint.

### Automated WLED 1D preparation

**Test date:** 2026-11-24

SparkleMap automatically prepared WLED for custom ledmap deployment.

#### Initial state

- WLED version: 16.0.1
- Physical LED count: 256
- Matrix panel count: 0
- Matrix panel records: 0
- Existing mapping file: ledmap.json
- Existing ledmap size: 945 bytes

#### Recovery package

SparkleMap created and requested a download of a recovery package
containing:

- cfg.json
- bkp.cfg.json
- presets.json
- ledmap.json
- Runtime WLED state
- Runtime WLED device information
- Full WLED configuration object

#### Automated preparation

SparkleMap:

1. Deleted ledmap.json.
2. Deleted 2d-gaps.json when present.
3. Posted the following configuration through /json/cfg:

```json
{
  "hw": {
    "led": {
      "matrix": {
        "mpc": 0,
        "panels": []
      }
    }
  }
}
```

4. Rebooted WLED.
5. Waited for WLED to reconnect.
6. Verified that no mapping files remained.
7. Verified that the physical LED count remained 256.

### Post-reboot result

WLED omitted the matrix configuration object after reboot.

This is a valid representation of ordinary 1D Strip mode.

SparkleMap interpreted the omitted matrix object as:

- Matrix panel count: 0
- Matrix panel records: 0
- Active custom map files: 0

The WLED 2D Configuration page displayed:
```
1D Strip
```

### Conclusion

Automatic WLED 1D preparation passed.

SparkleMap can safely:

- Back up WLED configuration and mapping files
- Remove active mapping files
- Set matrix panel count to zero
- Reboot WLED
- Monitor reconnection
- Verify ordinary 1D Strip mode
- Preserve the configured physical LED count

The automatic preparation workflow is ready to be integrated with the tested automated ledmap.json installer.

### RC2 automated deployment and validator-addressing regression

**Test date:** 2026-11-24

**SparkleMap build:**

```text
0.5.0-beta.1-rc2
```

**WLED version:**

```text
16.0.1
```

#### Test fixture

- Physical LEDs: 256
- Physical installation: four connected 8 x 8 panels
- Generated logical dimensions: 32 x 8
- Layout mode: Complete rectangular grid
- Deployment method: Automated ledmap.json installation
- Native validation method: PixelForge scrolling text

#### Automated deployment results

SparkleMap completed the integrated deployment workflow:

1. Connected to WLED.
2. Verified the physical LED count was 256.
3. Verified the generated map dimensions were 32 x 8.
4. Generated a recovery package.
5. Backed up:
   - cfg.json
   - bkp.cfg.json
   - presets.json
6. Removed existing ledmap.json and 2d-gaps.json files.
7. Posted a zero-panel matrix configuration through /json/cfg.
8. Rebooted WLED and verified ordinary 1D Strip preparation.
9. Uploaded the generated map as ledmap.json.
10. Read the installed file back and confirmed an exact byte-for-byte
    match.
11. Rebooted WLED again.
12. Verified:
    - Physical LED count: 256
    - Logical width: 32
    - Logical height: 8
    - Active map ID: 0

The automated deployment checks passed.

#### WLED-native validation

PixelForge scrolling text displayed correctly after deployment.

This confirmed that WLED loaded ledmap.json and correctly applied the
generated map to its native logical 2D rendering pipeline.

The user confirmed WLED-native validation after deployment.

Result:

```text
Automated WLED deployment: Passed
Installed ledmap.json verification: Passed
WLED reboot and reconnection: Passed
Logical dimensions: Passed
Active map ID: Passed
PixelForge native validation: Passed
```

#### SparkleMap static-pattern regression

After ledmap.json was installed, SparkleMap's static-line and shape
validation patterns appeared jumbled.

The diagnostic log showed that SparkleMap continued translating logical
cells through the generated map before sending individual LED commands.

For example, a horizontal logical line was translated into physical
indices such as:

```text
231–224
167–160
103–96
39–32
```

This addressing method is correct while WLED is in raw 1D scanning mode,
before ledmap.json is installed.

After ledmap.json is installed, WLED interprets individual segment
addresses as logical positions and applies ledmap.json internally.
SparkleMap therefore applied the mapping a second time:

```text
Logical validation pattern
→ SparkleMap logical-to-physical translation
→ WLED interprets values as logical addresses
→ WLED applies ledmap.json
→ incorrect physical output
```

The regression was caused by double application of the map.

#### Required validator modes

SparkleMap requires two explicit validation modes.

##### Generated-map physical validation

Use before installing ledmap.json:

```text
Logical cell
→ generated.map[logical cell]
→ raw physical LED index
```

Purpose:

- Validate the generated mapping while WLED remains in raw 1D mode
- Confirm physical LEDs correspond to SparkleMap's logical preview

##### Installed WLED-map validation

Use after installing ledmap.json:

```text
Logical cell
→ logical segment index
→ WLED applies ledmap.json
→ physical LED
```

Purpose:

- Confirm WLED installed and applies the generated map correctly
- Exercise the same mapping path used by native WLED effects

SparkleMap should automatically change to Installed WLED-map validation
after the automated deployment workflow passes.

#### Duplicate pattern transmissions

The diagnostic log also showed duplicate transmissions for some pattern
changes.

Examples included:

- Center point sent twice
- Vertical divider sent twice
- Circle sent twice

The pattern-change handler was triggering both:

1. An immediate update
2. A queued live-preview update

The corrected implementation should cancel any pending debounce and send
the newly selected pattern exactly once.

#### Conclusion

The deployed ledmap.json and WLED-native rendering pipeline passed.

The static-pattern failure did not indicate a bad scan, map, upload, or
WLED configuration. The failure was isolated to SparkleMap's
post-deployment validator, which applied the generated map twice.

Final status:

```text
Raw scan data: Passed
Map generation: Passed
Automated WLED preparation: Passed
Automated ledmap.json installation: Passed
Installed-file comparison: Passed
Reboot persistence: Passed
WLED-native PixelForge validation: Passed
SparkleMap post-deployment validation: Failed
Root cause: Double application of ledmap.json
Map rescan required: No
Map regeneration required: No
Application correction required: Yes
```

#### RC2.1 requirements

- Add explicit physical and installed-map validation modes.
- Automatically select installed-map mode after deployment succeeds.
- Send logical indices after ledmap.json is installed.
- Continue using generated physical indices before installation.
- Display the active validation mode in the interface.
- Cancel pending debounce when a pattern change is sent immediately.
- Send each pattern change exactly once.

### RC2.1 installed-map validation correction

**Test date:** 2026-11-24

**SparkleMap build:**

```text
0.5.0-beta.1-rc2.1
```

**WLED version:**

```text
16.0.1
```

#### Test fixture

- Physical LEDs: 256
- Physical installation: four connected 8 x 8 panels
- Logical dimensions: 32 x 8
- Deployment method: Automated 1D preparation and ledmap.json installation
- Validation mode after deployment: Installed WLED map using logical outputs

#### Results

RC2.1 completed the following successfully:

- Connected to WLED.
- Generated a valid 32 x 8 regular map.
- Inspected the deployment target.
- Created a recovery package.
- Removed stale mapping files.
- Configured ordinary 1D Strip mode.
- Rebooted and reconnected to WLED.
- Uploaded ledmap.json.
- Verified ledmap.json byte-for-byte.
- Verified 256 physical LEDs.
- Verified logical dimensions of 32 x 8.
- Verified map ID 0.
- Automatically changed validation addressing to Installed WLED map.
- Confirmed WLED-native validation after deployment.
- Confirmed SparkleMap logical validation patterns matched the matrix.

The diagnostic log confirmed:

```text
validationMode: installed-wled-map
generatedMapTranslationApplied: false
```

This shows that SparkleMap sent logical addresses and allowed WLED to
apply ledmap.json. The previous double-mapping defect was corrected.

#### Pattern tests

The following patterns operated correctly in installed-map mode:

- Static line
- Horizontal divider
- Vertical divider
- Center cross
- Circle
- Square
- Logical canvas outline
- All mapped pixels
- 45-degree line

The user confirmed the physical pattern matched the logical preview.

#### Relative-thickness observation

The Center Point pattern selected no logical cells at small relative
thickness values on the 32 x 8 matrix.

The logical center of an even-dimension matrix is located between four
cells:

```text
Center X: 15.5
Center Y: 3.5
Distance to each nearest cell center: approximately 0.707 cell
```

At the default relative thickness of 5 percent:

```text
Shorter dimension: 8 cells
Raw thickness: 0.4 cell
Applied minimum thickness: 1 cell
Center-point radius: 0.5 cell
```

A radius of 0.5 cell does not reach any of the four nearest cell centers.
The first visible result occurred at approximately 18 percent:

```text
Effective thickness: 1.44 cells
Center-point radius: 0.72 cell
```

That radius reaches the four cells nearest the center.

This is a pattern-geometry issue rather than a WLED addressing or map
installation failure.

#### Recommended correction

Center Point should not depend on the shared line-thickness radius.
SparkleMap should always select the nearest mapped logical cell or cells:

- Odd width and odd height: one center cell
- Even width or even height: the two nearest center cells on that axis
- Even width and even height: four center cells
- Sparse maps: nearest mapped cell or cells to the mathematical center

The Center Point pattern should hide or disable the thickness control.
A future optional Center Marker Size control may allow:

```text
1 cell
2 x 2 cells
3 x 3 cells
```

#### Additional observations

- An initial sparse 24 x 16 generation attempt assigned only 209 of 256
  detections and correctly failed. Switching to regular 32 x 8 succeeded.
- Some slider movements produced diagnostic entries with no changed
  addresses. This is expected when different slider values quantize to
  the same selected logical cells.
- A small number of near-simultaneous duplicate diagnostic entries were
  still observed during rapid slider movement. This did not change the
  final physical result but can be reduced by suppressing no-op log
  entries and tightening the live-update queue.

#### Conclusion

```text
Automated deployment: Passed
Installed ledmap.json: Passed
WLED-native validation: Passed
Installed-map addressing correction: Passed
SparkleMap pattern validation: Passed
Relative Center Point behavior: Needs minor correction
Release impact: Non-blocking usability defect
```

RC2.1 is considered a successful build. The Center Point calculation
should be corrected in RC2.2 before beta release packaging.











