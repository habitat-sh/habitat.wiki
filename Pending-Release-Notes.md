## New Features
- Support for Linux ARM architecture (aarch64).
## Improvements
- Upgraded PowerShell version to 7.5.4.
- Updated several downstream dependencies that addressed various security vulnerabilities and code that was no longer actively maintained.
## Bug Fixes
-
## Backward Incompatibilities
- Updated Handlebars implementation. See our [Upgrade Guide](https://docs.chef.io/habitat/upgrade/#update-handlebars-in-habitat-templates) for potential breaking changes to Chef Habitat template files.
- Removed support for Linux 2 kernel.
- Moved Chef Habitat cli, supervisor, and other component packages from the `core` origin to the `chef` origin.
- The default channel for `core` packages is no longer `stable` but `base`. See [this documentation](https://docs.chef.io/habitat/supported_packages/package_refresh_strategy/) for more information on the package refresh strategy for `core` packages.
- Removed deprecated support for hook file names that include underscores (eg. post_run). Please use dashes (eg. post-run) instead.
- Removed deprecated `user.toml` path in `/hab/svc/<service_name>/user.toml`. Please use `/hab/user/<service_name>/config/user.toml` instead.
- Removed deprecated `--environment` and `--application` arguments from `hab svc load`. These args had been ignored for some time but using them in Chef Habitat 2.0 and greater will result in an error.
- Removed support for the deprecated `reload` hook. Please use the `reconfigure` hook instead.
- Removed deprecated `hab sup status` command. Please use `hab svc status` instead.
- Removed deprecated support for `hab pkg export docker` command. Please use `hab pkg export container` instead.