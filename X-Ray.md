# X-Ray Overview
AWS X-Ray provides an end-to-end visual map of the flow of requests within serverless applications. It aggregates the data gathered from individual services in the application into a single unit called a trace. You can use this trace to follow the path of an individual request as it passes through each service or tier in your application so that you can pinpoint where issues are occurring.

To use AWS X-Ray, install the AWS X-Ray SDK and the X-Ray Daemon onto your systems (e.g. EC2 instance, ECS cluster, On-Prem Data Center). The X-Ray SDK sends data (e.g. data about incoming and outgoing HTTP requests made to a Java application) to the X-Ray daemon which buffers segments in a queue and uploads them to X-Ray in batches.

# Integrated Services
AWS Services that integrate with X-Ray:
* ELB
* Lambda
* API Gateway
* EC2
* Elastic Beanstalk

# Supported Languages
Supported languages:
* Java
* Go
* Node.js
* Python
* Ruby
* .NET