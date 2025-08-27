## Improvements
- Added two new CLI flags to `hab pkg export tar`, giving you more control over what gets included in the final tar ball. The `--no-hab-bin` option excludes the `/hab/bin` (or `C:\hab\bin` on Windows) directory from the exported tar ball. The `--no-hab-sup` option excludes the `core/hab-sup` (Supervisor) and `core/hab-launcher` packages.

- Updates the embedded PowerShell runtime used to execute Habitat Supervisor hooks on windows platforms to 7.2.24.

- Updates The .net runtime used by the `windows-service` package to .net 8.

## Bug Fixes
- Add retry logic to `hab pkg install` that avoids `ACCESS DENIED` errors on Windows when antivirus software is scanning new packages.