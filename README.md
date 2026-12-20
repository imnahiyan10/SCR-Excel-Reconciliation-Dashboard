# SCR Excel Reconciliation Dashboard

A browser-based tool for reconciling Excel X (required workbook) against Excel Y (reference workbook).

## Business rules

- Match SCR values between the two workbooks.
- If Excel Y has UDD Status exactly equal to `Discontinue` (case-insensitive by default), clear the SCR and its associated Client Name in Excel X.
- For every other matched status, update the Client Name in Excel X from Excel Y.
- Keep DP Point, port information, and unrelated cells unchanged.
- Process every occurrence of an SCR in Excel X.
- Flag conflicting duplicate SCR records in Excel Y and blank reference Client Names for manual review.
- Never modify Excel Y or overwrite the original Excel X.

## Use

1. Open the GitHub Pages website.
2. Select Excel X and Excel Y.
3. Choose the correct worksheets and map the required columns.
4. Select the row-based or multi-SCR-per-row layout.
5. Review the proposed changes carefully.
6. Confirm to download the updated copy of Excel X and the processing report.

Processing takes place in the browser. The workbooks are not uploaded to GitHub or a server. An internet connection is required to load ExcelJS from its CDN.

**Note:** ExcelJS may not preserve VBA macros in .xlsm files. Use .xlsx files whenever possible and keep backups.
