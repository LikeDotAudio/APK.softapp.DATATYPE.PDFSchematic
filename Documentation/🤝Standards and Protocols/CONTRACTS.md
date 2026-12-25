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

The page declares its name, inputs, outputs, controls and problem codes (`js/pdfApp.js:19`). The problem codes are `bad_input` and `save_failed` (`js/pdfApp.js:35`), from the shared catalogue `contracts/problems/problems.json`.

| Name | Value |
|---|---|
| Editor | `Vector Schematic PDF Exporter` (`js/pdfHost.js:7`) |
| Block type | `schematic_titleblock` (`js/pdfHost.js:8`) |

## Host messages and behaviour

| Item | Contract | Kept by |
|---|---|---|
| Default title | project `STUDIO COMPLEX A`, drawing `SYSTEM SCHEMATIC`, rev `1.0`, engineer `Anthony Kuzub`, sheet `01`, totalSheets `04` | `js/pdfHost.js:11` |
| `load` | only the six fields are taken, as strings; `null` or absent fields keep their value | `js/pdfHost.js:15` |
| Block with none of the six fields | the default title shows, with problem `bad_input` | `js/pdfApp.js:39` |
| `request` answer | `{block: {type, ...fields}, meta: {filename: "titleblock", title: "<project> sheet <sheet>"}}` | `js/pdfHost.js:39` |
| Field edit | the block is reported to the CAD as changed | `js/pdfApp.js:54` |
| Save | `host.save(block, {filename: "titleblock"})` returns how it saved: `host` (to the CAD) or a JSON download | `js/pdfApp.js:64` |

## Page dependencies and manifest

| Item | Contract | Kept by |
|---|---|---|
| Scripts, in order | vendored `apk-contracts.global.js`, `/FrontEnd/shared/apk-bus.js` (served by the node), vendored `apk-softapp.js`, then `js/pdfApp.js` as a module | `index.html:44` |
| `window.APKSoftapp` | without it the page draws, and Save says `NOT SAVED: SHARED CODE MISSING` | `js/pdfApp.js:66` |
| `display.json` | `name`, `icon`, `group` `Pipeline`, `subGroup` `Translators & Formats`, `stage` `07c`, `description`, `app` `APK:Softapps/DATATYPE/DATATYPE.PDFSchematic/index.html` | `display.json` |

## Tests

`npm test` runs `node --test` over `tests/` (`package.json:7`). `tests/host-world.cjs` validates the messages against the CAD's `contract/host@1/host.schema.json` when the CAD repository is in the same tree.

## Audit coverage

Audit of 2026-12-24. Read: `index.html`, `js/pdfApp.js`, `js/pdfExport.js`, `js/pdfHost.js`, `display.json`, `package.json`, `tests/*`, `README.md`. Not read: `vendor/` (copies of shared code, not first-party).
