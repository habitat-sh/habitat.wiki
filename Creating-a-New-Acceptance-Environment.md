**NOTE: This is for spinning up a completely new acceptance environment, not editing an existing one.**

Let's use Terraform to spin up a new acceptance environment!

# Pre-Requisites
* Access to habitat team 1password account (talk to a current Habitat team member)
* Access to the Habitat AWS account (talk to the Chef help desk)
* IAM account on the AWS account (talk to a current Habitat team member and ask them to create an IAM account on the Habitat AWS account for you)
* Fastly access (talk to Jamie)

# Set up
* Install [Terraform 0.9.x](https://www.terraform.io/downloads.html) to your local machine
* Head over to the [cloud-environments repo](https://github.com/habitat-sh/cloud-environments/)
* Clone cloud-environments to your local workstation.

## Add yourself to the cloud-enviroments repo
* Open up cloud-environments/habitat-common/iam.tf with your preferred text editor
* Add a new resource that looks like this (put it near the others that follow this model)
  ```bash
  resource "aws_iam_user" "nshamrell" {
    name = "your_active_directory_user_name"
  }
  ```
* Then add you resource to the users hash that looks like this
  ```bash
    users = [
      "${aws_iam_user.adam.name}",
      "${aws_iam_user.eeyun.name}",
      "${aws_iam_user.fnichol.name}",
      "${aws_iam_user.jdunn.name}",
      "${aws_iam_user.reset.name}",
      "${aws_iam_user.jblack.name}",
      "${aws_iam_user.smurawski.name}",
      "${aws_iam_user.tasha.name}",
      "${aws_iam_user.mwrock.name}",
      "${aws_iam_user.nshamrell.name}",
      "${aws_iam_user.salam.name}",
      "${aws_iam_user.cmaier.name}",
    ]
  }
  ```
## Setup up your AWS profile
