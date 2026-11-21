# SparkleMap Roadmap

Project: SparkleMap

Status: Active Development

Goal:
Create an open-source LED mapping platform for WLED with functionality similar to Twinkly's mapping system while remaining hardware-independent and privacy-friendly.

---

# Phase 0: Foundation

Status: Complete

Objectives:

- Create GitHub repository
- Configure Cloudflare Pages
- Configure custom domain
- Establish branching workflow
- Create project documentation

Deliverables:

- README.md
- PROJECT_CONTEXT.md
- ROADMAP.md
- Testing procedures

Success Criteria:

- Automated deployment functional
- Branch workflow validated
- Development environment established

---

# Phase 1: Feasibility Validation

Goal:
Verify that browser-based LED detection and WLED communication are reliable enough for a practical mapping solution.

---

## Phase 1A: WLED Connectivity

Status: Complete

Objectives:

- Connect to WLED JSON API
- Retrieve device information
- Retrieve LED count
- Verify communication reliability

Success Criteria:

- Device information displayed
- LED count detected
- Multiple test requests successful

---

## Phase 1B: LED Control Verification

Status: Complete

Objectives:

- Illuminate selected LEDs
- Illuminate LED ranges
- Verify indexing behavior
- Test response timing

Success Criteria:

- Individual LED activation verified
- Correct LED addresses confirmed
- Responsive control loop established

---

## Phase 1C: Camera-Based LED Detection

Status: In Progress

Objectives:

- Access camera through browser
- Capture video frames
- Detect illuminated LEDs
- Record image coordinates

Testing Notes:

Current test environment:

- WLED matrix layout
- Diffused LEDs
- Handheld camera
- Variable lighting conditions

Success Criteria:

- LED detection consistency greater than 95%
- Coordinate accuracy sufficient for mapping
- Acceptable performance in browser

---

# Phase 2: Reliable 2D Mapping

Goal:
Generate usable WLED 2D maps automatically.

---

## Phase 2A: Sequential Scan Engine

Objectives:

- Illuminate LEDs sequentially
- Capture positions
- Store coordinates

Success Criteria:

- Complete scan of entire strand
- No duplicate LED assignments
- Minimal missed LEDs

---

## Phase 2B: Detection Improvements

Objectives:

- Noise filtering
- Brightness threshold tuning
- Motion tolerance
- Adaptive detection algorithms

Challenges:

- Diffused LEDs
- Reflection artifacts
- Ambient light variation
- Camera auto-exposure

Success Criteria:

- Consistent results in typical home environments

---

## Phase 2C: Mapping Visualization

Objectives:

- Display detected coordinates
- Highlight suspicious detections
- Allow manual correction

Success Criteria:

- User can verify full layout visually

---

## Phase 2D: WLED Export

Objectives:

- Generate WLED-compatible mapping output
- Export JSON
- Validate structure

Success Criteria:

- Exported maps function in WLED without modification

---

# Phase 3: Advanced Mapping

Goal:
Improve mapping quality and support more complex installations.

---

## Phase 3A: Dense LED Support

Objectives:

- Handle closely spaced LEDs
- Improve separation accuracy
- Reduce false detections

---

## Phase 3B: Large Installation Optimization

Objectives:

- Support 1,000+ LEDs
- Improve memory efficiency
- Reduce scan duration

---

## Phase 3C: Scan Recovery

Objectives:

- Resume interrupted scans
- Save partial progress
- Recover from connection loss

---

# Phase 4: Multi-View Mapping

Goal:
Allow users to capture installations from multiple camera positions.

---

## Phase 4A: Alignment Markers

Objectives:

- Illuminate known LEDs
- Identify overlap regions
- Anchor separate scans

Success Criteria:

- Multiple scans can be aligned reliably

---

## Phase 4B: View Stitching

Objectives:

- Merge multiple viewpoints
- Resolve duplicates
- Improve coordinate accuracy

Success Criteria:

- Larger portions of installations can be mapped

---

## Phase 4C: Surface Reconstruction

Objectives:

- Flatten merged views
- Generate enhanced 2D mappings
- Improve complex object representation

Special Considerations:

- Handheld cameras
- Tree movement
- Partial object motion

---

# Phase 5: User Experience

Goal:
Make SparkleMap practical for everyday users.

---

## Features

- Project save/load
- Scan wizard
- Guided setup
- Mapping validation tools
- Connection troubleshooting
- Mobile-friendly UI

Success Criteria:

- New users can complete a mapping without documentation

---

# Phase 6: Ecosystem Integration

Potential Features:

- Direct upload to WLED
- QR code project sharing
- Multi-controller support
- Preset storage
- Community map library

---

# Phase 7: Commercial Enhancements

Potential Monetization:

Free:

- Basic mapping
- WLED export
- Standard visualizer

Premium:

- Advanced reconstruction
- Large-installation optimization
- Project cloud sync
- Commercial deployment tools

Important:

Core WLED mapping functionality should remain available to the community.

---

# Long-Term Vision

SparkleMap becomes the preferred mapping solution for WLED users by providing:

- Browser-based operation
- Privacy-friendly processing
- Open-source development
- Hardware independence
- Multi-view mapping capabilities
- Twinkly-like user experience without vendor lock-in
