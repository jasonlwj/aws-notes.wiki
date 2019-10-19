# X-Ray Overview
AWS X-Ray provides an end-to-end visual map of the flow of requests within serverless applications. It aggregates the data gathered from individual services in the application into a single unit called a trace. You can use this trace to follow the path of an individual request as it passes through each service or tier in your application so that you can pinpoint where issues are occurring.

![](https://docs.aws.amazon.com/xray/latest/devguide/images/scorekeep-servicemap-lambda-node.png)

AWS X-Ray integrates with many AWS serverless services like DynamoDB, Lambda, API Gateway, etc. You can also instrument your own applications (running on EC2, Elastic Beanstalk environments, on-prem systems and EC2) to send data to X-Ray.

# Configuration
AWS X-Ray requires both the AWS X-Ray SDK and the X-Ray Daemon installed on your systems. The X-Ray SDK sends data (e.g. data about incoming and outgoing HTTP requests made to a Java application) to the X-Ray daemon which buffers segments in a queue and uploads them to X-Ray in batches.

## On-Prem & EC2 Instances
Install the X-Ray daemon on your EC2 instance or on-prem server.

On an EC2 instance, use a user data script to automatically run the X-Ray daemon upon launching the instance:
```
#!/bin/bash
curl https://s3.dualstack.us-east-2.amazonaws.com/aws-xray-assets.us-east-2/xray-daemon/aws-xray-daemon-3.x.rpm -o /home/ec2-user/xray.rpm
yum install -y /home/ec2-user/xray.rpm
```

## Elastic Beanstalk
Enable the X-Ray daemon by including the `xray-daemon.config` configuration file in the `.ebextensions` directory of your source code.

**.ebextensions/xray-daemon.config:**
```
option_settings:
  aws:elasticbeanstalk:xray:
    XRayEnabled: true
```

## Elastic Container Service
Install the X-Ray daemon in its own Docker container on your ECS cluster alongside your app.