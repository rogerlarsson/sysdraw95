# SysDraw 95 — Design Document

## 1. Architecture Overview

**SysDraw 95** is a self-contained, single-file (`sysdraw95.html`) client-side vector diagramming application built with vanilla JavaScript, HTML5, CSS custom properties, and native SVG DOM manipulation. Zero build steps or runtime dependencies are required (Tailwind CSS is optional for utility layout; all core themes and bevels are pure CSS).

## 2. State & Data Model

A single centralized `state` object serves as the sole source of truth:

* **`elements[]`**: An ordered array of plain JSON objects representing z-index layers from bottom to top (`rect`, `circle`, `line`, `arrow`, `text`).

* **`selectedIds[]`**: IDs of currently active elements (supports single, `Shift+Click`, marquee drag, and `Ctrl+A` multi-selection).

* **Canvas & UI Flags**: `tool`, `zoom`, `paperSize` (`A4`/`A3`/`A2`), `orientation`, `gridVisible`, `snapToGrid`, and `retroMode` (`1995` vs `2026` CSS variable theme).

## 3. Rendering Pipeline

`render()` performs a declarative, full-canvas reconciliation into three distinct SVG `<g>` layers:

1. **`#ui-grid-layer`**: Canvas background fill and minor/major grid patterns (excluded during export).

2. **`#shapes-layer`**: User shapes, dynamic color-matched `<marker>` arrowheads, and multiline `<tspan>` text labels. Standalone `text` boxes measure glyph metrics via an offscreen `<canvas>` (`fitTextBoxToContent`) so bounding boxes automatically fit font changes.

3. **`#selection-layer`**: Dashed selection outlines, 8-point box resize handles, line endpoint handles, and active marquee selection boxes.

## 4. Interaction & Text Editing

* **Pointer State Machine (`interaction`)**: Translates pointer coordinates into SVG space (`(client - rect) / zoom`) and manages `create`, `move`, `resize`, `endpoint`, and `marquee` modes with optional 10px grid snapping and 45° angle locking (`Shift`).

* **Dual-Synced Text Editing**: Text can be edited live via the right-hand Properties Inspector or directly on the canvas using a positioned `<textarea>` overlay (`#inline-text-editor`) triggered by double-clicking, `Enter`, or `F2`.

## 5. Undo / Redo & Persistence

* **Global Snapshots**: `pushHistory()` appends deep clones (`JSON.parse(JSON.stringify(state.elements))`) to a capped 50-step chronological stack (`state.history`).

* **Branching**: `Undo` (`Ctrl+Z`) and `Redo` (`Ctrl+Y`) move `historyIndex` across full-canvas states. Making a new edit after undoing trims forward redo states while preserving all prior history.

* **Auto-Save**: Every committed mutation serializes `elements` and page settings to `localStorage`.

## 6. Export Pipeline

* **SVG**: Clones the live `<svg>` node, strips `#ui-grid-layer` and `#selection-layer`, injects a solid background `<rect>`, and serializes clean XML via `XMLSerializer`.

* **PNG (2x Retina)**: Draws the clean SVG blob onto an offscreen HTML5 `<canvas>` scaled by `2x` and exports via `canvas.toBlob()`.

* **Project File**: Exports/imports raw `state` snapshots as `.json`.