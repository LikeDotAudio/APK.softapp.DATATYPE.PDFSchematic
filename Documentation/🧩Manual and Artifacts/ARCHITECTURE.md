# Architecture: DATATYPE.PDFSchematic

A static page with no build step.

| Part | File | Role |
|---|---|---|
| page wiring | `js/pdfApp.js` | fields, preview, print, save |
| drawing | `js/pdfExport.js` | title block SVG |
| CAD block | `js/pdfHost.js` | `schematic_titleblock` in and out |
| style | `index.html` | screen and `@media print` rules |

## Data flow

```text
CAD block or defaults ─▶ state ─▶ SVG preview ─▶ print dialog ─▶ PDF
                              └▶ CAD block or titleblock.json
```
