# Lambda
AWS Lambda is an event-driven serverless computing platform. It will run code provided by the user in response to events, and all the resources required when running a Lambda instance are automatically provisioned and managed by AWS. 

AWS Lambda currently supports the following languages for its function code:
* **NodeJS**
* **C#**
* **Java**
* **Python**
* **Go**

## Events
Events that can trigger a Lambda function include:
* Uploading data to S3 or DynamoDB
* API Gateway receiving a HTTP request or an API call via the AWS SDK
  * Entire backends can be built using Lambda, as a set of serverless functions interacting with each other

## Terminology
**Serverless**: You don't manually manage or provision servers to do run your code. AWS does it for you. You get charged based on how much resources you use, not by pre-purchased units of capacity.