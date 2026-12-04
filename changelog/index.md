---
title: Changelog
layout: page
nav_order: 100
---

# Changelog

---

## v3.0.5
_5/12/2026_

- Actually fixed the compilation errors that should have been fixed previous version. Please report any bugs regarding UE 5.7 misbehaving with this new version
- Fixed `PerInstanceRandom` not working anymore.

---

## v3.0.4
_25/09/2026_

- Fixed shader compilation errors in UE5.8 due to changes in `Vertex Factory` requirements and common code.

---

## v3.0.3
_29/04/2026_

- Fixed [Demo Map](https://github.com/Theuntextured/AsyncConveyorPlugin/releases/latest)
  - Also added a bezier spline conveyor demo
- Fixed Bezier splines not working correctly

---

## v3.0.2
_29/03/2026_

- Fixed `Nodes` and `Connections` properties in the `Conveyor Component Data` struct being marked as `BlueprintReadOnly` rather than `BlueprintReadWrite`.

---

## v3.0.1
_3/02/2026_

- Improved performance by reducing the amount of discarded rendering data gathered.
- Removed `WorkerSize` property from [Conveyor Settings](/AsyncConveyorPlugin/settings/)
- Added `Conveyor Segment Grid Size` property to [Conveyor Settings](/AsyncConveyorPlugin/settings/)

---

## v3.0.0
_2/02/2026_

- Complete rewrite of the plugin
  - Note: This is a breaking change. Everything made with v2 or v1 will not work with v3
