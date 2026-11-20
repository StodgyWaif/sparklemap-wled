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
