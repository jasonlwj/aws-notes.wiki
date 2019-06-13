# AWS Notes
## Directory
### Core Infrastructure
* [[IAM]]: User accounts and identities (you need to think about accounts early on!)
* [[EC2]]: Virtual servers and associated components, including:
  * [[Load Balancers|ELB]]: CLBs and ALBs
  * [[Auto Scaling]]: Capacity scaling (adding and removing servers based on load)
  * [[EBS]]: Network-attached disks
* [[S3]]: Storage of files
* [[Route 53]]: DNS and domain registration
* [[VPC]]: Virtual networking, network security, and co-location; you automatically use
* [[CloudFront]]: CDN for hosting content
* [[CloudWatch]]: Alerts, paging, monitoring
### Managed services
Existing software solutions you could run on your own, but with managed deployment.
* [[RDS]]: Managed relational databases (managed MySQL, Postgres, and Amazon’s own Aurora database)
* [[EMR]]: Managed Hadoop
* [[Elasticsearch]]: Managed Elasticsearch
* [[ElastiCache]]: Managed Redis and Memcached
### Optional but important infrastructure
* [[Lambda]]: Running small, fully managed tasks “serverless”
* [[CloudTrail]]: AWS API logging and audit (often neglected but important)
* [[CloudFormation]]: Templatized configuration of collections of AWS resources
* [[Elastic Beanstalk]]: Fully managed (PaaS) deployment of packaged Java, .NET, PHP, Node.js, Python, Ruby, Go, and Docker applications
* [[EFS]]: Network filesystem compatible with NFSv4.1
* [[ECS]]: Docker container/cluster management (note Docker can also be used directly, without ECS)
* [[EKS]]: Kubernetes (K8) Docker Container/Cluster management
* [[ECR]]: Hosted private Docker registry
### Special-purpose infrastructure
* [[DynamoDB]]: Low-latency NoSQL key-value store
* [[Glacier]]: Slow and cheap alternative to S3
* [[Kinesis]]: Streaming (distributed log) service
* [[SQS]]: Message queueing service
* [[Redshift]]: Data warehouse
* [[SES]]: Send and receive e-mail for marketing or transactions
* [[API Gateway]]: Proxy, manage, and secure API calls
* [[KMS]]: Store and manage encryption keys securely