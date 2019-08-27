# Elastic Beanstalk
Elastic Beanstalk is a service for deploying and scaling web applications, and handles the orchestration of the underlying infrastructure e.g. S3, ELB, EC2 with Auto-Scaling. 

## Concepts
### Application
An *application* is a collection of *environments*, *versions* and *environment configurations*.

### Application Version
An *application version* is a labeled iteration of deployable code for a web application (stored in S3).

### Environment
An *environment* is a collection of AWS resources running an application version e.g. EC2 instances with Auto-Scaling behind an ELB. Each environment runs only one application version at a time.

### Environment Configuration
An *environment configuration* is a collection of parameters and settings that define how an environment behaves.

![](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/images/clearbox-flow-00.png)