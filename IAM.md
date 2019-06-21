# Identity Access Management
The IAM service provides centralised control of your AWS account. The key entities in IAM are **Users**, **Groups**, **Roles** and **Policies**.

IAM is universal - your configured entities will span across all regions.

## Users
* Represents an identity that interacts with AWS
* Can have the following types of access:
  * **Programmatic Access**: Access the AWS API, CLI, SDK, etc. using an *access key ID* & *secret access key* 
  * **Management Console Access**: Login to the AWS Console with an *account name* & *password*
* Multiple users can be placed in *Groups*
* The root account is created when first setting up an AWS account. It has complete admin access. **Best practice is to delete the AWS root account access keys, use a dedicated IAM user with admin access instead**

### AWS CLI
Users with programmatic access can use the AWS CLI to interact with AWS resources via the command line.

For general use, the `aws configure` command is the fastest way to set up the AWS CLI.
```shell
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: json
```

## Roles
* Assigned to trusted entities and provides temporary access to AWS resources. Types of trusted entities:
  * AWS service e.g EC2, Lambda
  * Another AWS account belonging to you or 3rd party
  * Web identity (Cognito or any OpenID provider)
  * SAML 2.0 federation e.g your corporate directory
* Examples of roles being used:
  * Assigning a role to an EC2 instance, providing S3 read/write access
  * Assigning a role to a federated user signed in using an external identity provider (e.g. ActiveDirectory)
* Roles are preferred over users with access keys, e.g. instead of storing an access key on an EC2 instance's EBS volume, **a role should be assigned to the instance providing appropriate access.**

## Policy Documents
* A document that defines permissions and access to resources
* All access is denied by default unless specified otherwise
* “Deny” rules take priority over “Allow” rules
* Can be attached to *Users*, *Groups* and *Roles*

### A Sample IAM Policy Document

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ManageRichardAccessKeys",
            "Effect": "Allow",
            "Action": [
                "iam:*AccessKey*",
                "iam:GetUser"
            ],
            "Resource": "arn:aws:iam::*:user/division_abc/subdivision_xyz/Richard"
        },
        {
            "Sid": "ListForConsole",
            "Effect": "Allow",
            "Action": "iam:ListUsers",
            "Resource": "*"
        }
    ]
}
```

## Best Practices
* Activate MFA
* Give IAM users only the permissions they need
* Use IAM groups
* Apply an IAM password policy
* Use roles for applications that run of EC2 instances
* Rotate credentials regularly