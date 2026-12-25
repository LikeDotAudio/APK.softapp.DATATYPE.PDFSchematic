# Contracts: DATATYPE.PDFSchematic

Paths are relative to this repository.

## Title block, `schematic_titleblock`

| Field | Default | Kept by |
|---|---|---|
| `project`, `drawing`, `rev`, `engineer`, `sheet`, `totalSheets` | set by `defaultTitle()` | `js/pdfHost.js:9` |

`titleblock.json` is the download when there is no CAD.

## Exported functions

| Function | Result | Kept by |
|---|---|---|
| `generateTitleBlockSvg(project, sheet, totalSheets, opts)` | SVG string 800 x 500, all text escaped | `js/pdfExport.js:7` |
| `fromBlock`, `toBlock` | block to state and back | `js/pdfHost.js:15` |

## PDF output

`window.print()` (`js/pdfApp.js:61`). The print style hides the header and the field boxes (`index.html:19`).

## Host protocol

The CAD opens this page in a frame or a window. The page then talks to the CAD over `cad.like.audio/host@1` through the shared APKSoftapp client (`vendor/apk-softapp`). The CAD publishes that protocol. This repository does not restate it.

| Item | Value | Kept by |
|---|---|---|
| Editor name | see table below | `js/pdfHost.js:7` |
| Block type | see table below | `js/pdfHost.js:8` |
| Connection | `APKSoftapp.connectHost` | `js/pdfHost.js:30` |

## `describe()` (the `?` panel)

The page declares its inputs, outputs, controls and problem codes (`js/pdfApp.js:19`). The problem codes are (`js/pdfApp.js:35`). Each code comes from the shared catalogue `contracts/problems/problems.json`.


| Name | Value |
|---|---|
| Editor | `Vector Schematic PDF Exporter` |
| Block type | `schematic_titleblock` |

## Tests

`npm test` runs `node --test` over `tests/` (`package.json:7`).
