# Madelab CAD — User & Workshop Guide

This guide explains how to use **Madelab CAD** on Android tablets and styluses for custom furniture modeling, cabinet layout, and workshop preparation.

## 1. Core Concepts
- **Units & Scale:** Internal modeling units use `cm` (`1f = 10 mm`), matching SketchUp-style dimensioning.
- **Input Methods:** Designed for stylus/pointer precision alongside touch navigation.
- **Workflow Goal:** Keep modeling close to SketchUp's mental model — inference first, axis locking, and exact numeric entry.

## 2. Basic Modeling Workflow
1. **Navigate:** Orbit, pan, and zoom around the 3D workspace to inspect faces and edges.
2. **Create Parts:** Start from primitives or panels representing furniture boards (shelves, sides, backs, tops).
3. **Extrude (Push/Pull):** Pull a face to give a panel its thickness (for example, 18 mm panels or 12 mm box walls).
4. **Position & Transform:** Use **Move**, **Rotate**, and **Scale** to assemble components cleanly.
5. **Undo / Redo:** Step backward or forward while testing layout changes.

## 3. Rotate Tool (Target Behavior)
- **Hover Face Inference:** Moving the stylus or pointer over a 3D face should orient the protractor plane to that face before clicking, unless locked to an axis.
- **Snapping Targets:** Align pivots and reference points to `Endpoint`, `Midpoint`, `Center`, `Edge`, and `Face`.
- **Exact Angles:** Apply clean rotations from an immutable snapshot so dragging or typing values (such as `45` or `-90`) does not drift.

## 4. Workshop & Collaboration Notes
- **Cut Lists & Nesting:** Planned CSV export will group identical parts by dimensions (`Length`, `Width`, `Thickness` in mm), quantity, and material label for spreadsheets and nesting tools (such as DeepNest).
- **Repository Status:** Core project files are in this repository, while full source folders (`app` and `gradle`) are being synced via Git/AI tooling so builds can run cleanly.
- **Contributing:** Branch off `main`, keep changes focused on a single Issue, and verify builds in Android Studio before opening a Pull Request.
