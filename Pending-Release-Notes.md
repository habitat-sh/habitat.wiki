## Bug Fixes
- `stable` was still the default channel for downloading the supervisor if it did not exist when invoked by the launcher. This has been changed to `base`.
- The tar and container exporters were downloading the busybox package from `stable.` This has been changed to `base`.
- Hooks will download busybox or powershell from the `stable` channel if not present. This has been changed to `base`.
- All CLI documentation that references `hab setup` has been changed to reference `hab cli setup` instead.
- The kernel2 platform has been restored as a viable target in the underlying target verification code. While we will no longer be building kernel2 core packages or kernel2 compatible versions of Habitat binaries, kernel2 must remain a viable package target in order to store those packages in a builder instance.
