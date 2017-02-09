**Note:** 
* The build instructions will setup the infrastructure in AWS, other cloud providers are not configured
* This infrastructure if used as is, will cost you real money, The AWS infrastructure described here uses non-free entities.


###Requirements:
* JDK 1.8, maven 3.3.*, Thrift 0.93 for code development and building
* Terraform 0.8.6 for building infrastructure

###Lets get started:

* Checkout the source code `git clone https://github.com/airavata-courses/spring17-API-Server` for API-Server or `git clone https://github.com/airavata-courses/spring17-API-Server/tree/loadBalancer` for load balancer code
* Install Terraform, instructions [here](https://www.terraform.io/intro/getting-started/install.html)
* Configure your AWS credentials in your system, instructions [here](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-set-up.html)
* Terraform automatically fetches the AWS credentials, if they are stored in default path ($HOME/.aws/credentials), or else refer this [document](https://www.terraform.io/docs/configuration/providers.html) to set up manually.
* Navigate to spring17-api-server/build-scripts/terraform, type command `terraform plan`, if everything is setup correctly, the output should show the entities which will be created on AWS account.
* Finally if you type `terraform apply`, all those changes will be pushed to AWS.

**Important notes:** 
* Some parts of [userdata.sh](https://github.com/airavata-courses/spring17-API-Server/blob/master/build-scripts/terraform/userdata.sh) are specific to our project context, please change those thing accordingly.
* To set-up CICD, change .travis.yml and appspec.yml files with your account specific information.