# SparkleMap Phase 7 Beta Hardening Test Plan

Target release: `0.5.0-beta.1`

Branch: `feature/phase-7-beta-hardening`

## Test discipline

- Perform each test from the stable production hostname when instructed.
- Record SparkleMap build, WLED version, browser, device, configured LED count, logical dimensions, and result.
- Save the diagnostic log, raw scan JSON, generated `ledmap.json`, and screenshots for every complete workflow.
- Mark a test **Blocked** when WLED cannot be restored safely or a physical index is missing, duplicated, or geometrically collided.
- Optical confidence warnings may be accepted only after the generated map passes physical validation.

---

# Step 1: Complete-workflow regression

## 1A. Regular 32 x 8 matrix

### Fixture

- Physical LEDs: 256
- Installation: four connected 8 x 8 panels
- Logical map: 32 x 8
- Map mode: Complete rectangular grid

### Preparation

- [ ] Back up the current WLED configuration.
- [ ] Set WLED physical output length to 256.
- [ ] Set WLED to raw 1D strip mode.
- [ ] Remove or disable the active `ledmap.json`.
- [ ] Disable WLED 2D panel transformation.
- [ ] Reboot WLED.
- [ ] Recheck that SparkleMap reports 256 active LEDs.
- [ ] Mount the phone and frame all 256 LEDs.

### Scan

Recommended starting values:

```text
Start index: 0
End index: 255
Green threshold: 40
Brightness: 32
```

- [ ] Complete the full scan.
- [ ] Confirm WLED state restoration passes.
- [ ] Export the raw scan JSON.
- [ ] Save the diagnostic log.
- [ ] Record initial high-confidence count.
- [ ] Record retry count.
- [ ] Record final high-confidence count.
- [ ] Record unresolved count.
- [ ] Confirm no centroid collision below 0.5 processing pixel.

### Map generation

```text
Layout: Complete rectangular grid
Width: 32
Height: 8
Rotation: 0 degrees
Mirror horizontally: Off
Mirror vertically: Off
```

- [ ] Generate the map.
- [ ] Confirm 256 physical indices are assigned.
- [ ] Confirm missing physical indices: 0.
- [ ] Confirm duplicate physical indices: 0.
- [ ] Confirm all eight row populations equal 32.
- [ ] Download `ledmap.json`.

### Installation

Use the exact values displayed by SparkleMap. Expected values:

```text
Physical output length: 256
Strip or panel: 2D Matrix
Panel count: 1
Panel: Panel 0
First LED: Top Left
Orientation: Horizontal
Serpentine: Off
Width: 32
Height: 8
Horizontal offset: 0
Vertical offset: 0
Upload directly through /edit as ledmap.json
```

- [ ] Upload the map.
- [ ] Save the WLED 2D configuration.
- [ ] Allow WLED to restart.

### Physical validation

- [ ] PixelForge `TEST` is readable and correctly oriented.
- [ ] Horizontal divider behaves correctly.
- [ ] Vertical divider behaves correctly.
- [ ] 45 degree line behaves correctly.
- [ ] Logical canvas outline reaches all expected edges.
- [ ] All mapped pixels illuminates exactly 256 physical LEDs.
- [ ] Clear mapped LEDs succeeds.
- [ ] Restore saved WLED state succeeds.

### Result

```text
Status: Not run
Build:
WLED version:
Scan duration:
Final high confidence:
Unresolved:
Centroid collisions:
Map validation:
Physical validation:
Restoration:
Notes:
```

---

## 1B. Irregular 64-pixel sparse installation

### Fixture

- Physical LEDs: 64
- Installation: irregular three-loop test arrangement
- Logical map: 24 x 16
- Map mode: Sparse surface with empty cells

### Preparation

- [ ] Set WLED physical output length to 64.
- [ ] Set WLED to raw 1D strip mode.
- [ ] Remove or disable the active `ledmap.json`.
- [ ] Disable WLED 2D transformation.
- [ ] Reboot WLED.
- [ ] Recheck that SparkleMap reports 64 active LEDs.
- [ ] Verify the complete arrangement is visible and stationary.

### Scan

```text
Start index: 0
End index: 63
Green threshold: 40
Brightness: 32
```

- [ ] Complete the full scan.
- [ ] Confirm WLED restoration passes.
- [ ] Export the raw scan JSON.
- [ ] Save the diagnostic log.
- [ ] Confirm all 64 physical indices have centroids.
- [ ] Review non-high-confidence detections.
- [ ] Confirm no centroid collision below 0.5 processing pixel.

### Map generation

```text
Layout: Sparse surface with empty cells
Width: 24
Height: 16
Rotation: 0 degrees
Mirror horizontally: Off
Mirror vertically: Off
```

- [ ] Generate the sparse map.
- [ ] Confirm assigned indices: 64.
- [ ] Confirm empty logical cells: 320.
- [ ] Confirm missing physical indices: 0.
- [ ] Confirm duplicate physical indices: 0.
- [ ] Confirm maximum assignment error is below 1.0 logical cell.
- [ ] Confirm mean assignment error is below 0.5 logical cell.
- [ ] Download `ledmap.json`.

### Installation

Expected neutral WLED values:

```text
Physical output length: 64
Strip or panel: 2D Matrix
Panel count: 1
Panel: Panel 0
First LED: Top Left
Orientation: Horizontal
Serpentine: Off
Width: 24
Height: 16
Horizontal offset: 0
Vertical offset: 0
Upload directly through /edit as ledmap.json
```

- [ ] Upload the map.
- [ ] Save and restart WLED.

### Physical validation

- [ ] Static line matches the logical preview.
- [ ] Horizontal divider matches the preview.
- [ ] Vertical divider matches the preview.
- [ ] Center cross matches the preview.
- [ ] Circle responds to size, center X, and center Y.
- [ ] Square responds to size, center X, and center Y.
- [ ] Relative thickness works at 5%, 10%, and 20%.
- [ ] Cell thickness works at 1, 2, and 4 cells.
- [ ] Logical canvas outline behaves correctly.
- [ ] All mapped pixels illuminates exactly 64 physical LEDs.
- [ ] No physical LED above index 63 illuminates.
- [ ] Saved WLED state restores.

### Session regression

- [ ] Save the session.
- [ ] Refresh the same site origin.
- [ ] Resume the session.
- [ ] Export the session.
- [ ] Import the exported session.
- [ ] Confirm scan and map data remain available.

### Result

```text
Status: Not run
Build:
WLED version:
Scan duration:
Final high confidence:
Unresolved:
Centroid collisions:
Maximum assignment error:
Mean assignment error:
Map validation:
Physical validation:
Session regression:
Restoration:
Notes:
```

---

# Step 1 release gate

Step 1 passes only when:

- [ ] Both reference installations complete the full workflow.
- [ ] Both generated maps install successfully.
- [ ] No physical index is missing or duplicated.
- [ ] No unresolved centroid collision remains below 0.5 processing pixel.
- [ ] WLED restoration passes after scanning and validation.
- [ ] The regular matrix displays correctly oriented text.
- [ ] The irregular installation matches logical validation previews.
- [ ] Session resume works on the same stable origin.

Do not proceed to the failure-and-recovery release gate until both Step 1 results are recorded.
