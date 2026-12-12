# Restore Notes

Task label: light-topbar
Created at UTC: 2026-12-11T17:28:24Z
Project root: D:\projects\portfolio\avtoserv
Backup directory: D:\projects\portfolio\avtoserv\backup\20261211-202824-light-topbar

## Restore Existing Files

- Restore $(System.Collections.Specialized.OrderedDictionary.original_path):
  ```powershell
  Copy-Item -LiteralPath 'D:\projects\portfolio\avtoserv\backup\20261211-202824-light-topbar\files\D\projects\portfolio\avtoserv\index.html' -Destination 'D:\projects\portfolio\avtoserv\index.html' -Force
  ```

## Remove Newly Created Paths

No planned new paths were recorded.

## Verify

After restoring, run the project-specific build, test, or smoke check that matches the changed files.

