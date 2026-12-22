### Goal
Make the `Rotate` tool behave like SketchUp's Rotate tool with stylus/pointer hover support.

### Requirements
- **Hover Face Inference:** Before setting the pivot point, hovering/moving the pointer over a 3D face should dynamically orient the protractor plane to that face's normal (unless locked by an axis lock).
- **Snapping:** Support snapping to `Endpoint`, `Midpoint`, `Face/Bounds Center`, `On Edge`, and `On Face` with clear visual markers.
- **Clean Rotation:** Rotate from an immutable entity snapshot so dragging or typing an angle in Measurements (e.g. `45`, `-90`) applies cleanly without drift.
- Issue #2: Refactor: Split CadWorkspaceViewModel and CadViewport into smaller modules
### Goal
Reduce monolithic file size and improve maintainability and testability.

### Requirements
- Extract tool-specific state logic (`Rotate`, `Move`, `Scale`, measurement parsing) out of `CadWorkspaceViewModel.kt` into dedicated operation/handler classes.
- Separate gesture handling and 2D HUD/overlay drawing from `CadViewport.kt`.
- Ensure all existing unit tests pass and `Ctrl + F9` builds with zero warnings/errors.
Issue #3: Feature: Furniture Cut-List CSV Export
### Goal
Export modeled panels/components into a workshop-ready CSV cut list.

### Requirements
- Extract part dimensions (`Length`, `Width`, `Thickness` in mm), quantity, and material/label.
- Group identical parts automatically.
- Export as UTF-8 `.csv` file compatible with Excel, Google Sheets, and nesting tools (e.g. DeepNest).
