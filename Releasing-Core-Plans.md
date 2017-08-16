* Make sure you are using the core origin and have the core origin keys (those are in our shared 1password vault - if you don't have access, ask a Habitat core maintainer)
* If you haven't already, clone the core-plans repo
  ```bash
  $ git@github.com:habitat-sh/core-plans.git
  ```
* Create a branch
  ```bash
  $ git checkout -b 'new-release-plan' 
  ```
* Then change directories into the core plan you wish to release
  ```bash
  $ cd core-plan-to-release
  ```
* Increment the version number in plan.sh
* Enter the studio
  ```bash
  $ hab studio enter
  ```
* Build the package, when that is complete exit the studio
  ```bash
  (studio) $ build 
  (studio) $ exit
  ```
* Find your newly built hart in the results directory
  ```bash
  $ ls results
     my_new_build.hart
  ```
* Upload that new build to the public depot
  ```bash
  $ hab pkg upload results/my_new_build.hart
  ```
* When you first upload the build, it will be in the unstable branch.  Vet the build if necessary.
* Promote the build to stable
  ```bash
  $ hab pkg promote core/your_package/version/release
  ```
* And you should be done!

