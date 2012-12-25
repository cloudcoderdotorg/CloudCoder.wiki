This page explains how to provision and set up an Amazon EC2 server
to run the CloudCoder webapp.

## Create an AWS account

First, you'll need to create an [Amazon Web Services](http://aws.amazon.com/) account.
The good news is if you are creating a new account, you are eligible to receive
an EC2 micro instance for 1 year for free.  Log into the AWS console.  Click on
the **EC2** link: this will take you to the EC2 console.

## Configure a security group

The server you use to run the CloudCoder webapp needs to have the following ports open:

* 22 (SSH)
* 443 (HTTPS)
* 47374 (connections from CloudCoder builder servers)

You will need to configure a security group so that these ports are open.
Click on the **Security Groups** link in the EC2 console.  Click on the **Create
Security Group** button.  Call it "cloudcoder".  Choose "No VPC".  The dialog
should look something like this:

<img style="margin-left: 40px;" src="img/ec2CreateSecurityGroup.png" />
