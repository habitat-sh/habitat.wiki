* Open a Pull Request with your changes
* Before you merge, run these checks on your core plan (in the following examples it is the go plan) from the core-plans root.  If it flags errors, correct them.

  ```
  $ shellcheck --shell=bash --exclude=SC1090,SC1091,SC2034,SC2039,SC2148,SC2153,SC2154,SC2140 go/hooks/*
  $ pre-commit run --files go/*
  ```

* Request a review of your Pull Request, once approved, merge the Pull Request
* Head to https://bldr.habitat.sh/#/origins/core/packages and find your plan
* Watch the build
* If the build is successful, do any vetting you need to do. (I often do this by creating a sample plan that would use the core plan and set HAB_BLDR_CHANNEL="unstable" in the studio)
* If all looks good - promote the build to stable
  ```bash
  $ hab pkg promote core/your_package/version/release stable
  ```
* Any reverse dependencies in the core origin should rebuild automatically. However, we still need to promote them manually. (NOTE - we only promote core packages!  Don't promote packages for other origins!).
* See [How to Bulk Promote packages](https://github.com/habitat-sh/habitat/wiki/How-to-Bulk-Promote-packages) for instructions.
* And you should be done!

