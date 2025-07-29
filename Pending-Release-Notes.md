## New Features
- None

## Improvements
- None

## Bug Fixes
- Ports over PRs 9645 and 9674 bringing over umask fixes. These fixes ensure that the directories /hab/svc, /hab/svc/hooks, and /hab/svc/logs have permissions of 755 on systems when they are hardened such that a umask 077 is in effect.
- Backport NO_INSTALL_DEPS fix to v1.6 such addressing issues with package builds when `NO_INSTALL_DEPS` environment variable was set to a truthy value.
- Fixes unknown studio command in `hab pkg build -D`

## Backward Incompatibilities
- None
