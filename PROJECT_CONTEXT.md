## Project Overview

Project Name: SparkleMap

SparkleMap is an open-source LED mapping application designed specifically for the WLED ecosystem.

The long-term goal is to provide functionality similar to Twinkly's LED mapping system while remaining fully compatible with user-owned WLED controllers and addressable LED installations.

The application will allow users to:

- Scan LED installations using a camera.
- Automatically determine LED positions.
- Generate WLED-compatible 2D mapping data.
- Visualize LED locations.
- Validate mapping accuracy.
- Export mapping data directly for use in WLED.

Future versions may support multi-view reconstruction and limited 3D mapping using multiple camera positions.

---

## Primary Design Goals

1. Simple setup for non-technical users.
2. Browser-based operation whenever possible.
3. Processing performed locally on the user's device when feasible.
4. Minimal server costs.
5. Privacy-friendly architecture.
6. Open source development model.
7. Direct compatibility with existing WLED features.

---

## Current Architecture Direction

Hosting:

- GitHub repository
- Cloudflare Pages frontend hosting
- Custom development domain

Frontend:

- HTML
- CSS
- JavaScript
- TypeScript preferred for new code

Backend:

- Avoid backend dependencies unless required.
- Prefer client-side processing using browser APIs.
- Cloudflare Functions only when unavoidable.

---

## WLED Integration

Primary target:

- WLED 0.15+

Communication:

- JSON API
- HTTP requests

Important endpoints:

GET /json/info

GET /json/state

POST /json/state

Typical test command:

{
  "seg": {
    "i": [0]
  }
}

Capabilities required:

- Illuminate selected LEDs.
- Illuminate ranges of LEDs.
- Illuminate test patterns.
- Read LED counts.
- Verify controller connectivity.

---

## Mapping Workflow

Phase 1:

Single camera 2D mapping.

Expected process:

1. Connect to WLED.
2. User enters LED count.
3. Illuminate LEDs sequentially.
4. Capture camera frames.
5. Detect illuminated LED position.
6. Build coordinate map.
7. Display detected positions.
8. Export WLED-compatible mapping.

Phase 2:

Improved detection robustness.

Goals:

- Motion tolerance
- Better thresholding
- Dense LED support
- Diffused LED support
- False positive reduction

Phase 3:

Multi-view scanning.

Concept:

1. Perform initial 2D scan.
2. User moves camera.
3. Illuminate known LEDs for alignment.
4. Detect overlap between scans.
5. Merge multiple viewpoints.
6. Produce improved surface mapping.

This feature should tolerate:

- Handheld camera movement
- Partial object movement
- Tree branches moving in wind

---

## Supported Test Configurations

Current test hardware:

- WLED controller
- 2D LED matrix
- LEDs behind diffusing plastic

Testing conditions may include:

- Handheld camera operation
- Indoor lighting
- Variable LED spacing
- Moderate motion blur

Code should be designed to tolerate these conditions.

---

## Coding Standards

General:

- Favor readability over cleverness.
- Keep functions small and focused.
- Avoid unnecessary frameworks.
- Prefer modern browser APIs.

JavaScript:

- Use async/await.
- Avoid global variables.
- Prefer modules.

UI:

- Mobile-friendly.
- Responsive design.
- Clear status indicators.
- User-visible error messages.

---

## Performance Goals

Target:

- Handle 1,000+ LEDs.
- Maintain responsive UI.
- Complete typical mappings within minutes.
- Minimize network traffic.

Preferred approach:

- Camera processing on client device.
- Browser-based image analysis.
- Local data storage during session.

---

## Future Features

Potential roadmap items:

- 3D reconstruction
- Animation preview
- Direct WLED upload
- Multi-controller support
- Calibration wizard
- Project save/load
- Community map sharing
- Commercial premium features

---

## Copilot Instructions

When generating code for this project:

- Assume browser-first architecture.
- Assume WLED compatibility is required.
- Avoid introducing server-side processing unless justified.
- Prefer solutions that work on GitHub Pages and Cloudflare Pages.
- Consider performance with large LED counts.
- Explain tradeoffs when suggesting architectural changes.
- Maintain compatibility with future multi-view mapping features.
- Preserve a path toward open-source release.
