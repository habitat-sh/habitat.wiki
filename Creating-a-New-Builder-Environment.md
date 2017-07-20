**NOTE: This is for spinning up a completely new acceptance environment, not editing an existing one.**

Let's use Terraform to spin up a new acceptance environment!

# Pre-Requisites
* Access to habitat team 1password account (talk to a current Habitat team member)
* Access to the Habitat AWS account (talk to the Chef help desk)
* IAM account on the AWS account (talk to a current Habitat team member and ask them to create an IAM account on the Habitat AWS account for you)
* [AWS command line](https://aws.amazon.com/cli/)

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
* Open a pull request with these changes and ping @core-maintainers in Slack to review and merge it. 

## Setup up your AWS profile
* Head over to the Habitat AWS web console (you should be able to access this through Okta)
* Click on "IAM" under the "Security, Identity, and Compliance" heading
* Click on "Users" under "IAM Resources"
* Click on your user name (note - you will need to click on the name itself, not check the box)
* Click on "Security credentials" 
* Click on "Create Access key"
* Save the credentials (access key id and secret access key) some place safe
* Now head back to your workstation
* Run this command
  ```
    $ aws configure --profile habitat
  ```
* Fill in these values when prompted
  * AWS Access Key ID (which you just created)
  * AWS Secret Access Key (which you just created)
  * Default region (use "us-west-2")
  * Output format (leave as the default)

## Set up your certificates
* Head over the the Habitat team 1Password account
* Head to the Shared vault
* Click on "*.acceptance.habitat.sh SSL Cert"

### ssl_private_key
* Find the line that looks like this:
  ```
  ==star_acceptance_habitat_sh.key==
  ```
* Now copy everything below that line starting with 
  ```
  -----BEGIN PRIVATE KEY-----
  ```
  to
  ```
  -----END PRIVATE KEY-----
  ```
* Head back to your cloud-environments repo on your workstation and create a new file
  ```
    $ vim ssl_private_key
  ```
* Now paste what you just copied into that file, save, and close. (Make sure that "-----BEGIN PRIVATE KEY-----" and "----END PRIVATE KEY-----" are on separate lines!)

## ssl_certificate
* Now head back to the "*.acceptance.habitat.sh SSL Cert" in the team Habitat vault
* Find the line that looks like this: 
  ```
  ==star_acceptance_habitat_sh.crt==  
  ```
* Now copy everything below that line starting with 
  ```
  -----BEGIN CERTIFICATE-----
  ```
  to
  ```
  -----END CERTIFICATE-----
  ```
* Head back to your cloud-environments repo on your workstation and create a new file
  ```
    $ vim ssl_certificate
  ```
* Now paste what you just copied into that file, save, and close. (Make sure that "-----BEGIN CERTIFICATE-----" and "----END CERTIFICATE-----" are on separate lines!) 
## ssl_cert_chain
* Now head back to the "*.acceptance.habitat.sh SSL Cert" in the team Habitat vault
* Find the line that looks like this: 
  ```
  ==star_acceptance_habitat_sh.cacert==  
  ```
* Now copy everything below that line starting with 
  ```
  -----BEGIN CERTIFICATE-----
  ```
  to
  ```
  -----END CERTIFICATE-----
  ```
* Head back to your cloud-environments repo on your workstation and create a new file
  ```
    $ vim ssl_cert_chain
  ```
* Now paste what you just copied into that file, save, and close.  (Make sure that "-----BEGIN CERTIFICATE-----" and "----END CERTIFICATE-----" are on separate lines!) 

## Set up habitat-srv-admin key pair

One more key pair to go!

### Private habitat-srv-admin key
* Head to the team Habitat vault
* Click on "habitat-srv-admin - srv admin"
* Click the download button
* Place the downloaded file in ~/.aws

### Public habitat-srv-admin key
* Head back to the team Habitat vault
* Click on "habitat-srv-admin.pub - srv admin"
* Click the download button
* Place the downloaded file in ~/.aws

## Spin things up with Terraform

### Setting up your Terraform config

* First, you'll need to copy the builder-acceptance directory to a new one for your new environment
  ```
    $ cp -a builder-acceptance new-builder-place
  ```
* Then head into that directory
  ```
    $ cd new-builder-place
  ```
* Open up default.tf
  ```
    $ vim default.tf
  ```
* Comment out these lines:
  ```
  terraform {
    backend "s3" {
      bucket  = "habitat-terraform-state"
      key     = "builder-acceptance/terraform.tfstate"
      region  = "us-west-2"
      profile = "habitat"
    }
  }
  ```
* After commenting out, these should look like this:
  ```
  /*
  terraform {
    backend "s3" {
      bucket  = "habitat-terraform-state"
      key     = "builder-acceptance/terraform.tfstate"
      region  = "us-west-2"
      profile = "habitat"
    }
  }
  */
  ```
* Then find the line that looks like this:
  ```
  module "builder_environment" {
  ```
* This is the builder_environment resource.  In this resource, find the line that looks like this
  ```
  env                    = "acceptance"
  ```
* And change it to something like this:
  ```
  env                    = "new-builder-place"
  ```
* Save and close that file
* Now, you need to create a file with values for some of the variables used in the terraform config.  Create this file:
  ```
    $ vim terraform.tfvars
  ```
* And then add this content:
  ```
  connection_public_key = "~/.aws/habitat-srv-admin.pub"
  connection_private_key = "~/.aws/habitat-srv-admin"
  ssl_cert_chain = "../ssl_cert_chain"
  ssl_certificate = "../ssl_certificate"
  ssl_private_key = "../ssl_private_key"
  ```

### Spinning things up

* Run 
  ```
    $ terraform init
  ```
* Now run
  ```
    $ terraform plan
  ```
* Then run
  ```
    $ terraform apply
  ```
