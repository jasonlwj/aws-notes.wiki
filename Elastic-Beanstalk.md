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

## Using Elastic Beanstalk
1. Create an application
2. Upload an application version source bundle (e.g. a Java .war file)
3. Elastic Beanstalk automatically launches an environment to run the uploaded application version
4. You can now manage your environment, and deploy new application versions.

![](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/images/clearbox-flow-00.png)