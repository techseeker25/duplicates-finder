# duplicates-finder
This PowerShell script scans a target folder (including subfolders) for duplicate files using SHA256 hashes. It then: - Exports a detailed list of duplicates to a CSV file - Moves duplicate copies (keeping one original per group) into a quarantine folder - Logs skipped or error cases to a text file - Displays a summary report at the end.
