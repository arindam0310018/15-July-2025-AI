# Use Case 3: Convert Excel to CSV:-

| Short Copilot Prompt:- |
| --------- |

```
Attached is an Excel file.
Convert it to a semicolon-separated CSV (;) while preserving all data, columns, and records exactly as provided.
Generate a downloadable CSV file and confirm the total number of records converted.
```

| Detailed Copilot Prompt:- |
| --------- |

```
When an Excel file is uploaded:
- Read all records from the workbook.
- Convert the data to a semicolon-separated CSV (;).
- Preserve the original structure and values.
- Validate that no records are lost during conversion.
- Generate a downloadable CSV file.

Return:
  - Input record count
  - Output record count
  - Validation status (Success/Failed)
  - Download link to the generated CSV file
```
