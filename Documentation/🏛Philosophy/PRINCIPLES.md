# Principles: DATATYPE.PDFSchematic

| Principle | Kept by | Where it breaks |
|---|---|---|
| **The browser prints. The page draws vector.** No PDF library. | `js/pdfApp.js:61` | the paper size is chosen in the dialog |
| **Escape every drawn field.** | `js/pdfExport.js:4` | none |
| **The block is the contract.** | `js/pdfHost.js:9` | none |
| **A title block is not a model.** No IFC twin is written. | `js/pdfHost.js:22` | none |
| **Say what the page does.** | the `describe()` text (`js/pdfApp.js:21`) | `display.json` claims more |
