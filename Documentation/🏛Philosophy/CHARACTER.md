# Character: DATATYPE.PDFSchematic

A small and plain page. One sheet, six fields, and the browser does the PDF.

## It carries its origin
"Ported from OneThing gui-shell/export/exportSchematicPdf.ts" (`js/pdfExport.js:2`).

## It escapes what it draws
The preview is set as HTML, so the code notes that "generateTitleBlockSvg escapes every field it draws." (`js/pdfApp.js:15`)

## No IFC twin, on purpose
Commit history records the reason: a title block and a PDF are no model (ROAD-3583 r4). The other data pages save an `.ifc` twin. This one does not.

## A name that promises more
The launcher text speaks of multi-page schematics, cover pages and notes (`display.json:7`). The code draws a title block. Trust the code.
