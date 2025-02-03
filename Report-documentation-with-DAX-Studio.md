### Summary and Usage

You can find my DAX script for report documentation on GitHub: [DAX Documenter](https://github.com/fulopattilak/ms_power_bi/blob/f32054ff8dd96f24306750d4d43f543a3c6feed1/dax/documenter.txt).

The script provides a tabular summary of:
- Loaded tables (via Power Query or DAX)
- Power Query tables excluded from load
- Columns in loaded tables (including calculated columns)
- DAX measures
- Table relationships
- RLS roles and rules
- Incremental load rules

**How to Use**:

1. **Install DAX Studio**: I recommend using [MikeCarlo/BusinessOps](https://github.com/MikeCarlo/BusinessOps) to manage Power BI (PBI) extensions.
2. **Open the report**: Open the report in PBI Desktop.
3. **Connect to the report**: Open DAX Studio and connect to the report you want to document.
4. **Copy the script**: Paste the DAX Documenter script into DAX Studio's editor.
5. **Set the output**: Change the output to 'Static Excel'.
6. **Run the rcript**: Click the Run button (play icon) in DAX Studio.
7. **Save the file**: Save the generated Excel file.

### Justification

New reports need documentation, which could be a page in the report, a separate document, or a wiki page. I prefer external documentation for easier maintenance and sharing. This method:
- Avoids dependency on PBIX/PBIP files
- Bypasses PBI Desktop's limited documentation options
- Allows sharing without report access
- Facilitates easy movement, copying, and reproduction

### Background

After testing various third-party solutions, I found none offered simple, reproducible outputs. My script uses only PBI Desktop, DAX Studio, and Excel, avoiding the need for PBI premium capacity, XMLA endpoints, or REST API. It relies on officially supported DAX functions, making it likely future-proof.

### DEV Notes

Updates to DAX information functions from Microsoft may require the script to be adjusted. Future improvements could include additional DAX queries for data model statistics (e.g., record counts, column cardinality).
