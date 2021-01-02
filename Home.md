# Overview

Serverless computing is a Cloud Computing model in which a cloud provider such as AWS automatically manages the provisioning and allocation of compute resources. In Contrast with traditional cloud computing where the user is responsible for directly managing the underlying infrastructure. 

In AWS, one can deploy a "serverless" Application Architecture using AWS API Gateway that exposes these Services via an API that can be consumed publicly. In this post, we will cover this architecture as:

Web Client --> API Gateway --> Lambda --> S3

# Prerequisites

In order to follow this tutorial, you will need:

1. AWS Account
2. Terraform Installed
3. AWS CLI 
4. IAM Credentials with Suitable Access to create Lambda, S3, API Gateway calls. Simplest approach is to use, Administrative access to the target AWS Account. 

In the following section we will manually emulate an automatic build process using the zip command line tool and the AWS CLI. The latter must also have access to your AWS credentials, and the easiest way to achieve this is to provide them via environment variables so that they can be used by both the AWS CLI and Terraform.

Warning: Following this tutorial will create objects in your AWS account that will cost you money against your AWS bill.

# Building the Lambda Function Package

AWS Lambda expects a function's implementation to be provided as an archive containing the function source code and any other static files needed to execute the function.

Terraform is not a build tool, so the zip file must be prepared using a separate build process prior to deploying it with Terraform. For a real application we recommend automating your build via a CI system, whose job is to run any necessary build actions (library installation, compilation, etc), produce the deployment zip file as a build artifact, and then upload that artifact into an Amazon S3 bucket from which it will be read for deployment.

For the sake of this tutorial we will perform these build steps manually and build a very simple AWS Lambda function. Start by creating a new directory called example that will be used to create the archive, and place in it a single source file. We will use the JavaScript runtime in this example, so our file is called main.js and will contain the following source code:

_`'use strict'_

_exports.handler = function (event, context, callback) {_
  _var response = {_
    _statusCode: 200,_
    _headers: {_
      _'Content-Type': 'text/html; charset=utf-8',_
    _},_
    _body: '<p>Happy New Year!</p>',_
  _}_
  _callback(null, response)_
_}_
_`_

The above is the simplest possible Lambda function for use with API Gateway, returning a hard-coded "Happy New Year!" response in the object structure that API Gateway expects.

From your command prompt, change to the directory containing that file.

_`cd example`_

Next, zip up main.js and put the resulting file alongside your current working directory.

``zip ../example.zip main.js``

Change directories back to your original directory.

_`cd ..`_

In a real build and deploy scenario we would have an S3 bucket set aside for staging our archive and would use this to "hand off" these artifacts between the build and deploy process. For the sake of this tutorial we will create a temporary S3 bucket using the AWS CLI. S3 bucket names are globally unique, so you may need to change the --bucket= argument in the following example and substitute your new bucket name throughout the rest of this tutorial.

`_aws s3 mb  s3://terraform-serverless-example`

# Creating the Lambda Function

With the source code artifact built and uploaded to S3, we can now write our Terraform configuration to deploy it. In a new directory, create a file named lambda.tf containing the following configuration.

`_terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
    }
  }
}

provider "aws" {
   region = "us-east-1"
}

resource "aws_lambda_function" "example" {
   function_name = "ServerlessExample"

   # The bucket name as created earlier with "aws s3api create-bucket"
   s3_bucket = "terraform-serverless-example"
   s3_key    = "v1.0.0/example.zip"

   # "main" is the filename within the zip file (main.js) and "handler"
   # is the name of the property under which the handler function was
   # exported in that file.
   handler = "main.handler"
   runtime = "nodejs10.x"

   role = aws_iam_role.lambda_exec.arn
}

 # IAM role which dictates what other AWS services the Lambda function
 # may access.
resource "aws_iam_role" "lambda_exec" {
   name = "serverless_example_lambda"

   assume_role_policy = <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Action": "sts:AssumeRole",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Effect": "Allow",
      "Sid": ""
    }
  ]
}
EOF

}

_`

Each Lambda function must have an associated IAM role which dictates what access it has to other AWS services. The above configuration specifies a role with no access policy, effectively giving the function no access to any AWS services, since our example application requires no such access.

Before you can work with a new configuration directory, it must be initialized using terraform init, which in this case will install the AWS provider:

terraform init