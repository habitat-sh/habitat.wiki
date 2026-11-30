## New Features
### Windows ARM64 support

Chef Habitat now provides native aarch64-windows packages for the hab CLI, Studio, and tar exporter. On Windows ARM64 hosts, install.ps1 detects the host architecture and downloads and installs the corresponding ZIP from packages.chef.io.

The Supervisor and Launcher are not available as native Windows ARM64 packages. Consequently, tar exports on this platform do not include them.

### Builder channel management

- Use hab bldr channel list-packages <ORIGIN> <CHANNEL> to list packages in a channel. The command supports --limit , --json, an alternate Builder URL, and authentication for private origins.
- Use hab bldr channel list <ORIGIN> --filter <STRING> to filter channel names by a case-sensitive substring.
- Use hab bldr channel promote --check  to check package compatibility before promotion, and --snapshot to create a snapshot channel after promotion. Add --json for structured conflict or snapshot responses.
Builder compatibility: These promotion options require a recent Builder. Older Builders may ignore them and still promote packages; an empty success response cannot confirm that a compatibility check ran.

### Build environment improvements

ACLOCAL_PATH and CMAKE_PREFIX_PATH are now aggregated from package dependencies, making Autoconf and CMake dependencies easier to discover during builds.

## Bug Fixes

hab pkg upload now preserves Builder’s rejection reason—for example, an invalid signature or unknown signing key—instead of reporting every rejection as a malformed archive. Permanent rejections are no longer retried.

## Backwards Incompatibilities

- Windows installer channel selection: When -Channel is omitted, install.ps1 now honors HAB_BLDR_CHANNEL if set; previously it always defaulted to  stable. Pass -Channel stable explicitly to preserve the previous behavior.