**Note**: This rebuild process doesn't take Builder into account. It also does not cover a full manual universe rebuild at this time.

* Make sure you are using the core origin and have the core origin keys (those are in our shared 1password vault - if you don't have access, ask a Habitat core maintainer)
* If you haven't already, clone the core-plans repo
  ```bash
  $ git@github.com:habitat-sh/core-plans.git
  ```
* Create a branch or switch to the branch containing the PR you want to build
  ```bash
  $ git checkout -b 'new-release-plan'
  ```
  or
  ```bash
  (in the case that you're using extended git functionality)
  $ git pr <pr_number>
  ```
**Warning:** If no PR currently exists for the new release - Open up the plan.sh file in the core-plan you wish to release - bump the version number, update the SHAsum, commit that change and Open a PR with the change before continuing. We should never release new versions of packages without a PR attached to such a change.

* Get the order of reverse dependencies of the core plan you wish to release
  ```bash
  $ find . -name plan.sh | bin/build-dependent-order.rb core/go
  core/prometheus ./prometheus
  core/gox ./gox
  core/shield ./shield
  core/scaffolding-go ./scaffolding-go
  core/node_exporter ./node_exporter
  core/nats-streaming-server ./nats-streaming-server
  core/gnatsd ./gnatsd
  core/mongo-tools ./mongo-tools
  core/shield-agent ./shield-agent
  core/nats-top ./nats-top
  ```
* Run the standard [ShellCheck](https://github.com/koalaman/shellcheck) and [Pre-commit](http://pre-commit.com/) checks for the package you're planning to release and correct any errors
  ```
  $ shellcheck --shell=bash --exclude=SC1090,SC1091,SC2034,SC2039,SC2148,SC2153,SC2154,SC2140 go/hooks/*
  $ pre-commit run --files go/*
  ```
* Enter the studio at the root of the core-plans repo
  ```bash
  $ cd core-plans
  $ hab studio enter
  ```
* Build the package, followed by the reverse dependencies in the order you've received as output from the `build-dependent-order.rb` script and aggregate the depot upload messages for each one.
  ```bash
  (studio) $ build go && bin/depot-upload-message.sh 1> uploads.log
  (studio) $ build prometheus && bin/depot-upload-message.sh 1> uploads.log
  (studio) $ build gox && bin/depot-upload-message.sh 1> uploads.log
  ... etc ... etc ...
  (studio) $ exit
  ```
* Find your newly built harts in the results directory
  ```bash
  $ ls results
     my_new_build.hart
  ```
* Upload the newly built packages to the public depot
  ```bash
  $ hab pkg upload results/my_new_build.hart
  ```
* Optionally upload the newly built packages and promote them to stable
  ```bash
  $ hab pkg upload results/my_new_build.hart -c stable
  ```
* Otherwise, when you first upload the build, it will be in the unstable branch.  Vet the build if necessary.
* Promote the build to stable
  ```bash
  $ hab pkg promote core/your_package/version/release stable
  ```
* Finally post the aggregated depot upload messages as a comment to the PR, grab yourself an obligatory dank meme, and merge to master.
* And you should be done!

