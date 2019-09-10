# CloudFormation
AWS CloudFormation allows you to provision AWS infrastructure via a template JSON/YML file.

The main sections in a CloudFormation template:
* Parameters - specify variables requiring user input
* Conditions - define entities based on a condition e.g. provision resources based on environment, or specify AMI for and EC2 instance to deploy based on region
* Resources - the AWS resources to create
* Mappings - create custom mappings e.g. RegionMap for Region : AMI
* Transforms - reference code located in S3 e.g. Lambda code or reusable snipets of CloudFormation code

# SAM (Serverless Application Model)
Allows you to define and provision serverless applciations using CloudFormation.
Uses the SAM CLI commands to package and deploy:
* `samp package` - packages your application and uploads to S3
* `sam deploy` - deploys your serverless app using CloudFormation

# Nested Stacks
Allows you to re-use your CloudFormation code. Upload the template to S3 and it can be referenced in the Resources section in a CloudFormation template using the **Stack** resource type.