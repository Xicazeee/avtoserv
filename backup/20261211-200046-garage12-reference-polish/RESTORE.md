# Restore Notes

Task label: garage12-reference-polish
Created at UTC: 2026-12-11T17:00:47Z
Project root: D:\projects\portfolio\avtoserv
Backup directory: D:\projects\portfolio\avtoserv\backup\20261211-200046-garage12-reference-polish

## Restore Existing Files

- Restore $(System.Collections.Specialized.OrderedDictionary.original_path):
  ```powershell
  Copy-Item -LiteralPath 'D:\projects\portfolio\avtoserv\backup\20261211-200046-garage12-reference-polish\files\D\projects\portfolio\avtoserv\index.html' -Destination 'D:\projects\portfolio\avtoserv\index.html' -Force
  ```

## Remove Newly Created Paths

No planned new paths were recorded.

## Verify

After restoring, run the project-specific build, test, or smoke check that matches the changed files.

