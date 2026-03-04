## New Features
- Support for Linux ARM architecture (aarch64).
## Improvements
- Upgraded PowerShell version to 7.5.4.
- Updated several downstream dependencies that addressed various security vulnerabilities and code that was no longer actively maintained.
- Refresh-channel can be configured in `cli.toml` or `hab cli setup`.
## Bug Fixes
- Fix `hab pkg uninstall` to uninstall deps even if they have reverse deps as long as those reverse deps would have been included in the deletion tree.
## Backward Incompatibilities
- Updated Handlebars implementation. See our [Upgrade Guide](https://docs.chef.io/habitat/upgrade/#update-handlebars-in-habitat-templates) for potential breaking changes to Chef Habitat template files.
- Removed support for Linux 2 kernel.
- Removed Mesos and Cloud Foundry exporters
- Moved Chef Habitat cli, supervisor, and other component packages from the `core` origin to the `chef` origin.
- The default channel for `core` packages is no longer `stable` but `base`. See [this documentation](https://docs.chef.io/habitat/supported_packages/package_refresh_strategy/) for more information on the package refresh strategy for `core` packages.
- Removed deprecated support for hook file names that include underscores (eg. post_run). Please use dashes (eg. post-run) instead.
- Removed deprecated `user.toml` path in `/hab/svc/<service_name>/user.toml`. Please use `/hab/user/<service_name>/config/user.toml` instead.
- Removed deprecated `--environment` and `--application` arguments from `hab svc load`. These args had been ignored for some time but using them in Chef Habitat 2.0 and greater will result in an error.
- Removed support for the deprecated `reload` hook. Please use the `reconfigure` hook instead.
- Removed deprecated `hab sup status` alias for `hab svc status`.
- Removed deprecated `hab apply` alias for `hab config apply`.
- Removed deprecated `hab install` alias for `hab pkg install`.
- Removed deprecated `hab run` alias for `hab sup run`.
- Removed deprecated `hab setup` alias for `hab cli setup
- Removed deprecated `hab start` alias for `hab svc start`.
- Removed deprecated `hab stop` alias for `hab svc stop`.
- Removed deprecated `hab term` alias for `hab sup term`.
- Removed deprecated support for `hab pkg export docker` command. Please use `hab pkg export container` instead.
- `hab pkg export container` uses an updated docker cli which defaults to an API version that may be compatible with some docker engines. If exporting a package to a docker image and receiving an error that the API version is too high, one can set the `DOCKER_API_VERSION` environment variable to an acceptable version (eg. `1.41`).
- Entering an interactive Windows Docker Studio via `hab studio enter -D` is only supported on a host that can run a Windows Server 2025 image. This would include Windows 11, Windows Server 2025, and Windows Server 2022 running in Hyper-V mode.