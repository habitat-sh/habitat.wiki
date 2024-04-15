## Bug Fixes
- Fixes supervisor when started with `--peer-watch-file`. The supervisor now reads all peers in the file at startup.
- `Hab pkg install` validates missing tdeps that may have been manually removed.
- Fixes toToml helper bug introduced with previous toml crate update when rendering values rather than toml objects.
