## Improvements
- `hab studio enter -D` now works on Windows container hosts older than Windows Server 2025. This has the following caveat, you must be running in `process` isolation mode and not `hyperv` isolation mode. `process` isolation is the default on Windows server SKUs and `hyperv` is the default on on client SKUs. To force `hab studio enter` to use `process` isolation mode, Set $ENV:HAB_DOCKER_OPTS to '--isolation process'.
- Updated several downstream dependencies that addressed various security vulnerabilities.
- The `HAB_AUTH_TOKEN` environment variable is now applied to the `install` hook environment.
## Bug Fixes
- `hab license accept` no longer prompts.
- `hab pkg build` no longer errors with the `Remove-Item` command when deleting directories on Windows Server 2019. While this fix applies to code in the Habitat build system, individual package plan files may still be susceptible. To fix plan files failing to delete directories with `Remove-Item` on Windows Server 2019, use `cmd.exe /c RMDIR /S /Q "$my_directory"` instead of `Remove-Item -Recurse -Force "$my_directory"`.
- Fixed an edge case where `hab pkg uninstall` may error stating that a supervisor cannot be reached.
## Backward Incompatibilities
- The `base` channel is now the default channel for all origins - not just the `core` origin. Habitat package downloads no longer pull from the `stable` channel by default.
