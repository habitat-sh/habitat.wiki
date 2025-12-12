## New Features
-
## Improvements
-
## Bug Fixes
-
## Backward Incompatibilities
- Removed deprecated support for hook file names that include underscores (eg. post_run). Please use dashes (eg. post-run) instead.
- Removed deprecated `user.toml` path in `/hab/svc/<service_name>/user.toml`. Please use `/hab/user/<service_name>/config/user.toml` instead.
- Removed deprecated `--environment` and `--application` arguments from `hab svc load`. These args had been ignored for some time but using them in Chef Habitat 2.0 and greater will result in an error.
- Removed support for the deprecated `reload` hook. Please use the `reconfigure` hook instead.
- Removed deprecated `hab sup status` command. Please use `hab svc status` instead.
- Removed deprecated support for `hab pkg export docker` command. Please use `hab pkg export container` instead.