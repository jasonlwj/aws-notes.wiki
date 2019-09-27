# Lambda Overview
AWS Lambda is an event-driven serverless computing platform. It will run code provided by the user in response to events, and all the resources required when running a Lambda instance are automatically provisioned and managed by AWS. You can set an execution time to determine how long a function should run before timing out.

AWS Lambda currently supports the following languages for its function code:
* **NodeJS**
* **C#**
* **Java**
* **Python**
* **Go**

# Managing Functions
## Version Control
Lambda allows publishing multiple versions of the same function. 
* The latest version is referred to as `$latest`.
* Once a version is published it is immutable.

Traffic can be split to different function versions (e.g. for Blue/Green testing). Traffic cannot be split to `$latest` directly, instead create an alias that points to $latest and split traffic to there.

If your application uses an alias to refer to $latest, make sure to update it when uploading the code as the alias will not automatically point to the new code.

## Reserved Concurrency
There is a limit of 1000 concurrent executions per second. Exceeding the limit will result in a 429 Status Code (TooManyRequestsException). Contact AWS support to raise the limit. 

*Reserved concurrency* guarantees a set number of concurrent executions are always available to a critical function. To configure reserved concurrency on a function, use the `put-function-concurrency` command.

`$ aws lambda put-function-concurrency --function-name my-function --reserved-concurrent-executions 100`

# Invoking Functions
## Events
Events that can trigger a Lambda function include:
* Uploading data to S3 or DynamoDB
* API Gateway receiving a HTTP request or an API call via the AWS SDK
  * Entire backends can be built using Lambda, as a set of serverless functions interacting with each other

# Lambda Runtimes
When a Lambda function is invoked, an *execution context* is launched based on configuration settings you provided (e.g. memory, execution time). The execution context is a temporary runtime environment for initialising external dependencies (e.g. DB connections, HTTP endpoints). This enables "warm-starts" after the initial "cold-start". Once a Lambda function completes, the service freezes the execution context in anticipation for subsequent function invocations. This has the following implications:

* Objects declared outside the function's handler method remain initialised, e.g. DB connections.
* The `/tmp` directory can be used as temporary storage between invocations.
* Incomplete processes initiated by a previous invocation will resume.

# Monitoring
## Using AWS X-Ray
Lambda uses environment variables to communicate with the X-Ray daemon and configure the X-Ray SDK.

* **_X_AMZN_TRACE_ID** - The tracing header, which includes the sampling decision, trace ID, and parent segment ID.
* **AWS_XRAY_CONTEXT_MISSING** - The behaviour in the event that a tracing header is not available. Defaults to `LOG_ERROR`.
* **AWS_XRAY_DAEMON_ADDRESS** - The X-Ray daemon's address in the format: `IP_ADDRESS:PORT`.

# Lambda and VPCs
To enable a Lambda function to access resources inside a private VPC, you need to provide the VPC config to the function which include:
* private subnet ID (recommended to select 2 subnets for high availability mode)
* security group ID

Also ensure that the Lambda function has a service execution role that allows the creation of ENIs.

Lambda will use the VPC information to set up Elastic Network Interfaces (ENIs) using an IP from the private subnet CIDR range.

# Common Errors
## Larger workloads are not being processed.
Increase the function's execution time.
