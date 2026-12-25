# Operator manual: Vector Schematic PDF Exporter

## Purpose

The page draws a title block on one sheet. It prints the sheet as a vector PDF through the print dialog of the browser.

![The title block page with its default fields](../📸Shots/pdfschematic-page.png)

Figure 1. The six fields and the sheet preview with the default values.

## Before you start

- You need a web browser and a server that serves the Softapps folder.

## Start the page

1. Open the tile **Vector Schematic PDF Exporter** in APK.audio.
2. Or open `index.html` from a web server.

## Make a title block

1. Type the project name in the **Project** box.
2. Type the drawing name, revision and engineer.
3. Type the sheet number and the number of sheets.
4. Check the preview. It redraws as you type.
5. Press **Export / Print Vector PDF**.
6. Select **Save as PDF** in the print dialog.

CAUTION: Change the default project and engineer names before you print.

## Save the values

1. Press **💾 Save & Return** to send the title block to the CAD.
2. Without a CAD, the page downloads `titleblock.json`.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The print shows the entry fields. | The browser ignored the print style. | Use a current browser. |
| The PDF has no drawing content. | The page draws only the border and the title block. | Use the CAD to draw the schematic. |
| A card says the block is wrong. | The CAD block has a different type. | Open the page from a `schematic_titleblock` block. |

## Limits

- The page draws one sheet. It draws no schematic, no cover page and no revision history.
- The date is the current date in UTC.
- The sheet size is 800 by 500 units. It is not an ANSI or ISO paper size.
