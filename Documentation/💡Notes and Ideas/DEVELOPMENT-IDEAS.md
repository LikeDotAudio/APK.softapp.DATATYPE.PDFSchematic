# Development ideas: DATATYPE.PDFSchematic

Planned work lives in the APK.audio roadmap. These are directions that the code shows.

## Print is the export
The browser already makes vector PDF from SVG (`js/pdfApp.js:61`). The page needs no PDF writer and no server. A sheet with more content would still print the same way.

## Fields travel with the drawing
The title block is a CAD block with a fixed set of fields (`js/pdfHost.js:9`). The CAD can fill it from a project. The page stays a view of that block.
