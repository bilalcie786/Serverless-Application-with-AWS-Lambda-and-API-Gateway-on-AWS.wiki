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

