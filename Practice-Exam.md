AWS Questions
Quiz finished
Total score: 44 / 65 
67.69 %

You are responsible for the application logging solution for your company's existing applications running on multiple Amazon EC2 instances. Which of the following is the best approach for aggregating the application logs within AWS?

Answer(s): B. You can use the Amazon CloudWatch Logs Agent installer on existing Amazon EC2 instances to install and configure the CloudWatch Logs Agent.
- Amazon CloudWatch custom metrics
- Amazon CloudWatch Logs Agent
- Elastic Load Balancing listener
- An internal Elastic Load Balancing load balancer

You are designing an e-commerce web application that will scale to potentially hundreds of thousands of concurrent users. Which database technology is best suited to hold the session state for large numbers of concurrent users?

Answer(s): B NoSQL databases like Amazon DynamoDB excel at scaling to hundreds of thousands of requests with key/value access to user profile and session.
- Relational database using Amazon Relational Database Service (Amazon RDS)
- NoSQL database table using Amazon DynamoDB
- Data warehouse using Amazon Redshift
- Amazon Simple Storage Service (Amazon S3)

Which is an operational process performed by AWS for data ?

Answer(s): B All decommissioned magnetic storage devices are degaussed and physically destroyed in accordance with industry-standard practices.
- Advanced Encryption Standard (AES)-256 encryption of data stored on any shared storage device
- Decommissioning of storage devices using industry-standard practices
- Background virus scans of Amazon Elastic Block Store (Amazon EBS) volumes and Amazon EBS snapshots
- Replication of data across multiple AWS regions

Secure wiping of Amazon EBS data when an Amazon EBS volume is unmounted
Which of the following are benefits of using Amazon EC2 roles? (Choose 2 answers)

Answer(s): B, C. Amazon EC2 roles must still be assigned a policy. Integration with Active Directory involves integration between Active Directory and IAM via SAML.
- No policies are required.
- Credentials do not need to be stored on the Amazon EC2 instance.
- Key rotation is not necessary.
- Integration with Active Directory is automatic.

You have a workload that requires 1 TB of durable block storage at 1,500 IOPS during normal use. Every night there is an Extract, Transform, Load (ETL) task that requires 3,000 IOPS for 15 minutes. What is the most appropriate volume type for this workload?

Answer(s): A short period of heavy traffic is exactly the use case for the bursting nature of general-purpose SSD volumes-the rest of the day is more than enough time to build up enough IOPS credits to handle the nightly task. Instance stores are not durable, magnetic volumes cannot provide enough IOPS, and to set up a Provisioned IOPS SSD volume to handle the peak would mean spending money for more IOPS than you need.
- Use a Provisioned IOPS SSD volume at 3,000 IOPS.
- Use an instance store.
- Use a general-purpose SSD volume.
- Use a magnetic volume.

Can an Amazon Simple Notification Service (Amazon SNS) topic be recreated with a previously used topic name?

Answer(s): C Topic names should typically be available for reuse approximately 30-60 seconds after the previous topic with the same name has been deleted. The exact time will depend on the number of subscriptions active on the topic; topics with a few subscribers will be available instantly for reuse, while topics with larger subscriber lists may take longer.
- Yes. The topic name should typically be available after 24 hours after the previous topic with the same name has been deleted.
- Yes. The topic name should typically be available after 1-3 hours after the previous topic with the same name has been deleted.
- Yes. The topic name should typically be available after 30-60 seconds after the previous topic with the same name has been deleted.
- At this time, this feature is not supported.

You into EC2-Classic, and the instance has successfully passed the System Status Check and Instance Status Check. You attempt to securely connect to the instance via Secure Shell (SSH) and receive the response, WARNING: UNPROTECTED PRIVATE KEY FILE, after which the login fails. Which of the following is the cause of the failed login?

Answer(s): B If your private key can be read or written to by anyone but you, then SSH ignores your key.
- You are using the wrong private key.
- The permissions for the private key are too insecure for the key to be trusted.
- A security group rule is blocking the connection.
- A security group rule has not been associated with the private key.

Under a single AWS account, you have set up an Auto Scaling group with a maximum capacity of 50 Amazon Elastic Compute Cloud (Amazon EC2) instances in us-west-2. When you scale out, however, it only increases to 20 Amazon EC2 instances. What is the likely cause?

Answer(s): D Auto Scaling may cause you to reach limits of other services, such as the default number of Amazon EC2 instances you can currently launch within a region, which is 20.
- Auto Scaling has a hard limit of 20 Amazon EC2 instances.
- If not specified, the Auto Scaling group maximum capacity defaults to 20 Amazon EC2 instances.
- The Auto Scaling group desired capacity is set to 20, so Auto Scaling stopped at 20 Amazon EC2 instances.
- You have exceeded the default Amazon EC2 instance limit of 20 per region.

What origin servers are supported by Amazon CloudFront? (Choose 3 answers)

Answer(s): B, C, E Amazon CloudFront can use an Amazon S3 bucket or any HTTP server, whether or not it is running in Amazon EC2. A Route 53 Hosted Zone is a set of DNS resource records, while an Auto Scaling Group launches or terminates Amazon EC2 instances automatically. Neither can be specified as an origin server for a distribution.
- Amazon Route 53 Hosted Zone
- Amazon Simple Storage Service (Amazon S3) bucket
- HTTP server running on Amazon Elastic Compute Cloud (Amazon EC2)
- Amazon EC2 Auto Scaling Group

An HTTP server running on-premises
Which of the following are required elements of an Auto Scaling group? (Choose 2 answers)

Answer(s): A, D. An Auto Scaling group must have a minimum size and a launch configuration defined in order to be created. Health checks and a desired capacity are optional.
- Minimum size
- Health checks
- Desired capacity
- Launch configuration

Which of the following options will help increase the availability of a web server farm? (Choose 2 answers)

Answer(s): B, C Launching instances across multiple Availability Zones helps ensure the application is isolated from failures in a single Availability Zone, allowing the application to achieve higher availability. Whether you are running one Amazon EC2 instance or thousands, you can use Auto Scaling to detect impaired Amazon EC2 instances and unhealthy applications and replace the instances without your intervention. This ensures that your application is getting the compute capacity that you expect, thereby maintaining your availability.
- Use Amazon CloudFront to deliver content to the end users with low latency and high data transfer speeds.
- Launch the web server instances across multiple Availability Zones.
- Leverage Auto Scaling to recover from failed instances.
- Deploy the instances in an Amazon Virtual Private Cloud (Amazon VPC).

Add more CPU and RAM to each instance.
You are rolling out A and B test versions of a web application to see which version results in the most sales. You need 10 percent of your traffic to go to version A, 10 percent to go to version B, and the rest to go to your current production version. Which routing policy should you choose to achieve this?

Answer(s): B Weighted routing would best achieve this objective because it allows you to specify which percentage of traffic is directed to each endpoint.
- Simple routing
- Weightedrouting
- Geolocation routing
- Failoverrouting

Your company has 30 years of financial records that take up 15TB of on-premises storage. It is regulated that you maintain these records, but in the year you have worked for the company no one has ever requested any of this data. Given that the company data center is already filling the bandwidth of its Internet connection, what is an alternative way to store the data on the most appropriate cloud storage?

Answer(s): B Because the Internet connection is full, the best solution will be based on using AWS Import/Export to ship the data. The most appropriate storage location for data that must be stored, but is very rarely accessed, is Amazon Glacier.
- AWS Import/Export to Amazon Simple Storage Service (Amazon S3)
- AWS Import/Export to Amazon Glacier
- Amazon Kinesis
- Amazon Elastic MapReduce (AWS EMR)

Which of the following VPC resource would you use in order for Ec2-VPC instances to send traffic directly to S3?

Answer(s): D. An Amazon VPC endpoint enables you to create a private connection between your Amazon VPC and another AWS service without requiring access over the Internet or through a NAT device, VPN connection, or AWS Direct Connect.
- S3 Gateway
- IGW
- CGW
- VPC endpoint

How many nodes can you add to an Amazon ElastiCache cluster running Memcached?

Answer(s): C The default limit is 20 nodes per cluster.
- 1
- 5
- 20
- 100

You need to implement a service to scan Application Program Interface (API) calls and related events' history to your AWS account. This service will detect things like unused permissions, overuse of privileged accounts, and anomalous logins. Which of the following AWS Cloud services can be leveraged to implement this service? (Choose 3 answers)

Answer(s): A, B, E You can enable AWS CloudTrail in your AWS account to get logs of API calls and related events' history in your account. AWS CloudTrail records all of the API access events as objects in an Amazon S3 bucket that you specify at the time you enable AWS CloudTrail. You can take advantage of Amazon S3's bucket notification feature by directing Amazon S3 to publish object-created events to AWS Lambda. Whenever AWS CloudTrail writes logs to your Amazon S3 bucket, Amazon S3 can then invoke your AWS Lambda function by passing the Amazon S3 object-created event as a parameter. The AWS Lambda function code can read the log object and process the access records logged by AWS CloudTrail.
- AWS CloudTrail
- Amazon Simple Storage Service (Amazon S3)
- Amazon Route 53
- Auto Scaling

AWS Lambda
What administrative tasks are handled by AWS for Amazon Relational Database Service (Amazon RDS) databases? (Choose 3 answers)

Answer(s): A, B, and D Amazon RDS will launch Amazon Elastic Compute Cloud (Amazon EC2) instances, install the database software, handle all patching, and perform regular backups. Anything within the database software (schema, user accounts, and so on) is the responsibility of the customer.
- Regular backups of the database
- Deploying virtual infrastructure
- Deploying the schema (for example, tables and stored procedures)
- Patching the operating system and database software

Setting up non-admin database accounts and privileges
Which AWS database service is best suited for traditional Online Transaction Processing (OLTP)?

Answer(s): B Amazon RDS is best suited for traditional OLTP transactions. Amazon Redshift, on the other hand, is designed for OLAP workloads. Amazon Glacier is designed for cold archival storage.
- Amazon Redshift
- Amazon Relational Database Service (Amazon RDS)
- Amazon Glacier
- Elastic Database

Which type of DNS record should you use to resolve a domain name to another domain name?

Answer(s): B The CNAME record maps a name to another name. It should be used only when there are no other records on that name.
- A record
- ACNAME record
- SPF record
- APTR record

Which of the following Amazon Virtual Private Cloud (Amazon VPC) elements acts as a stateless firewall?

Answer(s): B A network ACL is an optional layer of security for your Amazon VPC that acts as a firewall for controlling traffic in and out of one or more subnets. You might set up network ACLs with rules similar to your security groups in order to add an additional layer of security to your Amazon VPC.
- Security group
- Network Access Control List (ACL)
- Network Address Translation (NAT) instance
- An Amazon VPC endpoint

Which type of record is commonly used to route traffic to an IPv6 address?

Answer(s): C An AAAA record is used to route traffic to an IPv6 address, whereas an A record is used to route traffic to an IPv4 address.
- A record
- ACNAME
- AArecord
- An MX record

Which of the following can be used to address an Amazon Elastic Compute Cloud (Amazon EC2) instance over the web? (Choose 2 answers)

Answer(s): Neither the Windows machine name nor the Amazon EC2 instance ID can be resolved into an IP address to access the instance.
- Windows machine name
- Public DNS name
- Amazon EC2 instance ID
- Elastic IP address

When building a Distributed Denial of Service (DDoS)-resilient architecture, how does Amazon Virtual Private Cloud (Amazon VPC) help minimize the attack surface area? (Choose 3 answers)

Answer(s): A, C, D The attack surface is composed of the different Internet entry points that allow access to your application. The strategy to minimize the attack surface area is to (a) reduce the number of necessary Internet entry points, (b) eliminate non-critical Internet entry points, (c) separate end user traffic from management traffic, (d) obfuscate necessary Internet entry points to the level that untrusted end users cannot access them, and (e) decouple Internet entry points to minimize the effects of attacks. This strategy can be accomplished with Amazon VPC.
- Reduces the number of necessary Internet entry points
- Combines end user traffic with management traffic
- Obfuscates necessary Internet entry points to the level that untrusted end users cannot access them
- Decouple Internet entry points to minimize the effects of attacks

Scales the network to absorb DDoS attacks
You have an application that for legal reasons must be hosted in the United States when U.S. citizens access it. The application must be hosted in the European Union when citizens of the EU access it. For all other citizens of the world, the application must be hosted in Sydney. Which routing policy should you choose in order to achieve this?

Answer(s): C You should route your traffic based on where your end users are located. The best routing policy to achieve this is geolocation routing.
- Latency-based routing
- Simple routing
- Geolocation routing
- Failover routing

Your order-processing application processes orders extracted from a queue with two Reserved Instances processing 10 orders/minute. If an order fails during processing, then it is returned to the queue without penalty. Due to a weekend sale, the queues have several hundred orders backed up. While the backup is not catastrophic, you would like to drain it so that customers get their confirmation emails faster. What is a cost-effective way to drain the queue for orders?

Answer(s): Spot Instances are a very cost-effective way to address temporary compute needs that are not urgent and are tolerant of interruption. That's exactly the workload described here. Reserved Instances are inappropriate for temporary workloads. On-Demand Instances are good for temporary workloads, but don't offer the cost savings of Spot Instances. Adding more queues is a non-responsive answer as it would not address the problem.
- Create more queues.
- Deploy additional Spot Instances to assist in processing the orders.
- Deploy additional Reserved Instances to assist in processing the orders.
- Deploy additional On-Demand Instances to assist in processing the orders.

Which of the following public identity providers are supported by Amazon Cognito Identity?

Answer(s): D Amazon Cognito Identity supports public identity providers-Amazon, Facebook, and Google-as well as unauthenticated identities.
- Amazon
- Google
- Facebook
- All of the above

What is the format of an IAM policy?

Answer(s): C. An IAM policy is a JSON document.
- XML
- Key/value pairs
- JSON
- Tab-delimited text

Your Amazon Virtual Private Cloud (Amazon VPC) includes multiple private subnets. The instances in these private subnets must access third-party payment Application Program Interfaces (APIs) over the Internet. Which option will provide highly available Internet access to the instances in the private subnets?

Answer(s): C You can use a NAT gateway to enable instances in a private subnet to connect to the Internet or other AWS services, but prevent the Internet from initiating a connection with those instances. If you have resources in multiple Availability Zones and they share one NAT gateway, resources in the other Availability Zones lose Internet access in the event that the NAT gateway's Availability Zone is down. To create an Availability Zone- independent architecture, create a NAT gateway in each Availability Zone and configure your routing to ensure that resources use the NAT gateway in the same Availability Zone.
- Create an AWS Storage Gateway in each Availability Zone and configure your routing to ensure that resources use the AWS Storage Gateway in the same Availability Zone.
- Create a customer gateway in each Availability Zone and configure your routing to ensure that resources use the customer gateway in the same Availability Zone.
- Create a Network Address Translation (NAT) gateway in each Availability Zone and configure your routing to ensure that resources use the Ngateway in the same Availability Zone.
- Create a NAT gateway in one Availability Zone and configure your routing to ensure that resources use that NAT gateway in all the Availability Zones.

Amazon Simple Storage Service (Amazon S3) is an eventually consistent storage system. For what kinds of operations is it possible to get stale data as a result of eventual consistency? (Choose 2 answers)

Answer(s): Amazon S3 provides read-after-write consistency for PUTs to new objects (new key), but eventual consistency for GETs and DELETEs of existing objects (existing key).
- GET after PUT of a new object
- GET or LIST after a DELETE
- GET after overwrite PUT (PUT to an existing key)
- DELETE after PUT of new object

Which of the following can be accomplished through bootstrapping?

Answer(s): Bootstrapping runs the provided script, so anything you can accomplish in a script you can accomplish during bootstrapping.
- Install the most current security updates.
- Install the current version of the application.
- Configure Operating System (OS) services.
- All of the above.

In Amazon Simple Workflow Service (Amazon SWF), a decider is responsible for what?

Answer(s): B The decider schedules the activity tasks and provides input data to the activity workers. The decider also processes events that arrive while the workflow is in progress and closes the workflow when the objective has been completed.
- Executing each step of the work
- Defining work coordination logic by specifying work sequencing, timing, and failure conditions
- Executing your work flow
- Registering activities and workflow with Amazon SWF

Elastic Load Balancing allows you to distribute traffic across which of the following?

Answer(s): B The Elastic Load Balancing service allows you to distribute traffic across a group of Amazon Elastic Compute Cloud (Amazon EC2) instances in one or more Availability Zones within a region.
- Only within a single Availability Zone
- Multiple Availability Zones within a region
- Multiple Availability Zones within and between regions
- Multiple Availability Zones within and between regions and on-premises virtualized instances running OpenStack

How long does Amazon CloudWatch keep metric data?

Answer(s): D. Amazon CloudWatch metric data is kept for 15 months.
- 1 day
- 2 days
- 1 week
- 15 months

How can you connect to a new Linux instance using SSH?

Answer(s): The public half of the key pair is stored on the instance, and the private half can then be used to connect via SSH.
- Decrypt the root password.
- Using a certificate
- Using the private half of the instance's key pair
- Using Multi-Factor Authentication (MFA)

You host a web application across multiple AWS regions in the world, and you need to configure your DNS so that your end users will get the fastest network performance possible. Which routing policy should you apply?

Answer(s): B You want your users to have the fastest network access possible. To do this, you would use latency-based routing. Geolocation routing would not achieve this as well as latency- based routing, which is specifically geared toward measuring the latency and thus would direct you to the AWS region in which you would have the lowest latency.
- Geolocation routing
- Latency-basedrouting
- Simple routing
- Weightedrouting

Which of the following is the Amazon side of VPC connection?

Answer(s): D. A CGW is the customer side of a VPN connection, and an IGW connects a network to the Internet. A VPG is the Amazon side of a VPN connection.
- EIP
- A CGW
- A IGW
- A VPG

Which of the following are true about the AWS shared responsibility model? (Choose 3 answers)

Answer(s): A, B, and D In the AWS shared responsibility model, customers retain control of what security they choose to implement to protect their own content, platform, applications, systems, and networks, no differently than they would for applications in an on-site data center.
- AWS is responsible for all infrastructure components (that is, AWS Cloud services) that support customer deployments.
- The customer is responsible for the components from the guest operating system upward (including updates, security patches, and antivirus software).
- The customer may rely on AWS to manage the security of their workloads deployed on AWS.
- While AWS manages security of the cloud, security in the cloud is the responsibility of the customer.

The customer must audit the AWS data centers personally to confirm the compliance of AWS systems and services.
You've been tasked with the creation of a highly-available, decoupled web application. Which of the following will not aid in that effort?

Answer(s): Elastic Load Balancer sending web traffic to instances is performance related.
- Change IAM credentials on the primary EC2 instance that allow it to modify the SQS queue.
- SQS queue that allows secondary EC2 instances to process jobs dropped by the primary instance.
- AutoScaling group that ensures a self-healing application.
- An Elastic Load Balancer that sends web traffic to instances with the least latency.

Your company wants to host its secure web application in AWS. The internal policies consider any connections to or from the web server as insecure and require application data protection. What approaches should you use to protect data in transit for the application? (Choose 2 answers)

Answer(s): B and D To protect data in transit from the clients to the web application, HTTPS with server certificate authentication should be used. To protect data in transit from the web application to the database, SSL/TLS for database connection should be used.
- Use BitLocker to encrypt data.
- Use HTTPS with server certificate authentication.
- Use an AWS Identity and Access Management (IAM) role.
- Use Secure Sockets Layer (SSL)/Transport Layer Security (TLS) for database connection.

Use XML for data transfer from client to server.
Which of the following AWS resources would you use in order for an EC2-VPC instance to resolve DNS names outside of AWS?

Answer(s): B. A DHCP option set allows customers to define DNS servers for DNS name resolution, establish domain names for instances within an Amazon VPC, define NTP servers, and define the NetBIOS name servers.
- A VPC peering connection
- A DHCP option set
- A routing rule
- An IGW

You have purchased an m3.xlarge Linux Reserved instance in us-east-1a. In which ways can you modify this reservation? (Choose 2 answers)

Answer(s): A, C. You can change the instance type only within the same instance type family, or you can change the Availability Zone. You cannot change the operating system nor the instance type family.
- Change it into two m3.large instances.
- Change it to a Windows instance.
- Move it to us-east-1b.
- Change it to an m4.xlarge.

Amazon Simple Storage Service (S3) bucket policies can restrict access to an Amazon S3 bucket and objects by which of the following? (Choose 3 answers)

Answer(s): Amazon S3 bucket policies cannot specify a company name or a country or origin, but they can specify request IP range, AWS account, and a prefix for objects that can be accessed.
- Company name
- IP address range
- AWS account
- Country of origin

Objects with a specific prefix
You are a solutions architect working for a large travel company migrating existing servers to AWS. You have recommended that they use a custom Amazon VPC and they have agreed. They will need a public subnet for web servers and a private subnet for their databases. They also require that the web servers and db servers are highly available and that there be a min of 2 web servers and 2 db servers each. How many subnets should you have to maintain high availability?

Answer(s): C. You need two public subnets (one for each Availability Zone) and two private subnets (one for each Availability Zone). Therefore, you need four subnets.
- 2
- 3
- 4
- 1

Your company has 17TB of financial trading records that need to be stored for seven years by law. Experience has shown that any record more than a year old is unlikely to be accessed. Which of the following storage plans meets these needs in the most cost- efficient manner?

Answer(s): B Amazon S3 and Amazon Glacier are the most cost-effective storage services. After a year, when the objects are unlikely to be accessed, you can save costs by transferring the objects to Amazon Glacier where the retrieval time is three to five hours.
- Store the data on Amazon Elastic Block Store (Amazon EBS) volume attached to t2.large instances.
- Store the data on Amazon Simple Storage Service (Amazon S3) with lifecycle policies that change the storage class to Amazon Glacier after one year, and delete the object after seven years.
- Store the data in Amazon DynamoDB, and delete data older than seven years.
- Store the data in an Amazon Glacier Vault Lock.

You are working for a small organization without a dedicated database administrator on staff. You need to install Microsoft Server Enterprise edition quickly to support an accounting back office application on Amazon Relational Database Service (Amazon RDS). What should you do?

Answer(s): B Provision SQL Server Enterprise Edition using the License Included option from the Amazon RDS Console.
- Launch an Amazon RDS DB Instance, and select Microsoft SQL Server Enterprise Edition under the Bring Your Own License (BYOL) model.
- Provision SQL Server Enterprise Edition using the License Included option from the Amazon RDS Console.
- SQL Server Enterprise edition is only available via the Command Line Interface (CLI). Install the command-line tools on your laptop, and then provision your new Amazon RDS Instance using the CLI.
- You cannot use SQL Server Enterprise edition on Amazon RDS. You should install this on to a dedicated Amazon Elastic Compute Cloud (Amazon EC2) Instance.

How many access keys may an AWS Identity and Access Management (IAM) user have active at one time?

Answer(s): C IAM permits users to have no more than two active access keys at one time.
- 0
- 1
- 2
- 3

Your team manages a popular website running Amazon Relational Database Service (Amazon RDS) MySQL back end. The Marketing department has just informed you about an upcoming television commercial that will drive thousands of new visitors to the website. How can you prepare your database to handle the load? (Choose 3 answers)

Answer(s): A, B, C. Vertically scaling up is one of the simpler options that can give you additional processing power without making any architectural changes. Read replicas require some application changes but let you scale processing power horizontally. Finally, busy databases are often I/O- bound, so upgrading storage to General Purpose (SSD) or Provisioned IOPS (SSD) can often allow for additional request processing.
- Vertically scale the DB Instance by selecting a more powerful instance class.
- Create read replicas to offload read requests and update your application.
- Upgrade the storage from Magnetic volumes to General Purpose Solid State Drive (SSD) volumes.
- Upgrade to Amazon Redshift for faster columnar storage.

Which of the following are the minimum required elements to create an Auto Scaling launch configuration?

Answer(s): A. Only the launch configuration name, AMI, and instance type are needed to create an Auto Scaling launch configuration. Identifying a key pair, security group, and a block device mapping are optional elements for an Auto Scaling launch configuration.
- Launch configuration name, Amazon Machine Image (AMI), and instance type
- Launch configuration name, AMI, instance type, and key pair
- Launch configuration name, AMI, instance type, key pair, and security group
- Launch configuration name, AMI, instance type, key pair, security group, and block device mapping

Which cryptographic method is used by AWS Key Management Service (AWS KMS) to encrypt data?

Answer(s): D AWS KMS uses envelope encryption to protect data. AWS KMS creates a data key, encrypts it under a Customer Master Key (CMK), and returns plaintext and encrypted versions of the data key to you. You use the plaintext key to encrypt data and store the encrypted key alongside the encrypted data. You can retrieve a plaintext data key only if you have the encrypted data key and you have permission to use the corresponding master key.
- Password-based encryption
- Asymmetric
- Shared secret
- Envelope encryption

Which DNS record should you use to configure the transmission of email to your intended mail server?

Answer(s): C You would use Mail eXchange (MX) records to define which inbound destination mail server should be used.
- SPF records
- A records
- MX records
- SOA record

Which service allows you to process nearly limitless streams of data in flight?

Answer(s): D The Amazon Kinesis services enable you to work with large data streams. Within the Amazon Kinesis family of services, Amazon Kinesis Firehose saves streams to AWS storage services, while Amazon Kinesis Streams provide the ability to process the data in the stream.
- Amazon Kinesis Firehose
- Amazon Elastic MapReduce (Amazon EMR)
- Amazon Redshift
- Amazon Kinesis Streams

Your company has its primary production site in Western Europe and its DR site in the Asia Pacific. You need to configure DNS so that if your primary site becomes unavailable, you can fail DNS over to the secondary site. Which DNS routing policy would best achieve this?

Answer(s): D Failover-based routing would best achieve this objective.
- Weighted routing
- Geolocation routing
- Simple routing
- Failover routing

Which of the following is NOT a recommended approach for customers trying to achieve strong compliance and governance over an entire IT control environment?

Answer(s): C Customers should ensure that they implement control objectives that are designed to meet their organization's own unique compliance requirements, therefore answer C is correct.
- Take a holistic approach: review information available from AWS together with all other information, and document all compliance requirements.
- Verify that all control objectives are met and all key controls are designed and operating effectively.
- Implement generic control objectives that are not specifically designed to meet their organization's compliance requirements.
- Identify and document controls owned by all third parties.

Which of the following is not a supported Amazon Simple Notification Service (Amazon SNS) protocol?

Answer(s): D. Amazon DynamoDB is not a supported Amazon SNS protocol.
- HTTPS
- AWS Lambda
- Email-JSON
- Amazon DynamoDB

With regard to vulnerability scans and threat assessments of the AWS platform, which of the following statements are true? (Choose 2 answers)

Answer(s): A, C AWS regularly scans public-facing, non-customer endpoint IP addresses and notifies appropriate parties. AWS does not scan customer instances, and customers must request the ability to perform their own scans in advance, therefore answers A and C are correct.
- AWS regularly performs scans of public-facing endpoint IP addresses for vulnerabilities.
- Scans performed by AWS include customer instances.
- AWS security notifies the appropriate parties to remediate any identified vulnerabilities.
- Customers can perform their own scans at any time without advance notice.

Which of the following is a valid report, certification, or third-party attestation for AWS? (Choose 3 answers)

Answer(s): A, B, D There is no such thing as a SOC 4 report, therefore answer C is incorrect.
- SOC1
- PCI DSS Level 1
- SOC4
- ISO 27001

You have a web application that contains both static content in an Amazon Simple Storage Service (Amazon S3) bucket-primarily images and CSS files-and also dynamic content currently served by a PHP web app running on Amazon Elastic Compute Cloud (Amazon EC2). What features of Amazon CloudFront can be used to support this application with a single Amazon CloudFront distribution? (Choose 2 answers)

Answer(s): C, E Using multiple origins and setting multiple cache behaviors allow you to serve static and dynamic content from the same distribution. Origin Access Identifiers and signed URLs support serving private content from Amazon CloudFront, while multiple edge locations are simply how Amazon CloudFront serves any content.
- Multiple Origin Access Identifiers
- Multiple signed URLs
- Multiple origins
- Multiple edge locations

Multiple cache behaviors
Your e-commerce application provides daily and ad hoc reporting to various business units on customer purchases. This is resulting in an extremely high level of read traffic to your MySQL Amazon Relational Database Service (Amazon RDS) instance. What can you do to scale up read traffic without impacting your database's performance?

Answer(s): C Amazon RDS read replicas provide enhanced performance and durability for Amazon RDS instances. This replication feature makes it easy to scale out elastically beyond the capacity constraints of a single Amazon RDS instance for read-heavy database workloads. You can create one or more replicas of a given source Amazon RDS instance and serve high-volume application read traffic from multiple copies of your data, thereby increasing aggregate read throughput.
- Increase the allocated storage for the Amazon RDS instance.
- Modify the Amazon RDS instance to be a Multi-deployment.
- Create a read replica for an Amazon RDS instance.
- Change the Amazon RDS instance DB engine version.

Using the correctly decrypted Administrator password and RDP, you cannot log in to a Windows instance you just launched. Which of the following is a possible reason?

Answer(s): None of the other options will have any effect on the ability to connect.
- There is no security group rule that allows RDP access over port 3389 from your IP address.
- The instance is a Reserved Instance.
- The instance is not using enhanced networking.
- The instance is not an Amazon EBS-optimized instance.

Which feature of AWS is designed to permit calls to the platform from an Amazon Elastic Compute Cloud (Amazon EC2) instance without needing access keys placed on the instance?

Answer(s): A. An instance profile is a container for an IAM role that you can use to pass role information to an Amazon EC2 instance when the instance starts.
- AWS Identity and Access Management (IAM) instance profile
- IAM Groups
- IAM Roles
- Amazon EC2 key pairs

Which of the following describes how Amazon Elastic MapReduce (Amazon EMR) protects access to the cluster?

Answer(s): C Amazon EMR starts your instances in two Amazon Elastic Compute Cloud (Amazon EC2) security groups, one for the master and another for the slaves. The master security group has a port open for communication with the service. It also has the SSH port open to allow you to securely connect to the instances via SSH using the key specified at startup. The slaves start in a separate security group, which only allows interaction with the master instance. By default, both security groups are set up to prevent access from external sources, including Amazon EC2 instances belonging to other customers. Because these are security groups in your account, you can reconfigure them using the standard Amazon EC2 tools or dashboard.
- The master node and the slave nodes are launched into an Amazon Virtual Private Cloud (Amazon VPC).
- The master node supports a Virtual Private Network (VPN) connection from the key specified at cluster launch.
- The master node is launched into a security group that allows Secure Shell (SSH) and service access, while the slave nodes are launched into a separate security group that only permits communication with the master node.
- The master node and slave nodes are launched into a security group that allows SSH and service access.

You need a secure way to distribute your AWS credentials to an application running on Amazon Elastic Compute Cloud (Amazon EC2) instances in order to access supplementary AWS Cloud services. What approach provides your application access to use short-term credentials for signing requests while protecting those credentials from other users?

Answer(s): D An instance profile is a container for an AWS Identity and Access Management (IAM) role that you can use to pass role information to an Amazon EC2 instance when the instance starts. The IAM role should have a policy attached that only allows access to the AWS Cloud services necessary to perform its function.
- Add your credentials to the UserData parameter of each Amazon EC2 instance.
- Use a configuration file to store your access and secret keys on the Amazon EC2 instances.
- Specify your access and secret keys directly in your application.
- Provision the Amazon EC2 instances with an instance profile that has the appropriate privileges.

You are restoring an Amazon Elastic Block Store (Amazon EBS) volume from a snapshot. How long will it be before the data is available?

Answer(s): The volume is created immediately but the data is loaded lazily. This means that the volume can be accessed upon creation, and if the data being requested has not yet been restored, it will be restored upon first request.
- It depends on the provisioned size of the volume.
- The data will be available immediately.
- It depends on the amount of data stored on the volume.
- It depends on whether the attached instance is an Amazon EBS-optimized instance.

An Auto Scaling group may use: (Choose 2 answers)

Answer(s): A, C. An Auto Scaling group may use On-Demand and Spot Instances. An Auto Scaling group may not use already stopped instances, instances running someplace other than AWS, and already running instances not started by the Auto Scaling group itself.
- On-DemandInstances
- Stoppedinstances
- Spot Instances
- On-premises instances

Already running instances if they use the same Amazon Machine Image (AMI) as the Auto Scaling group's launch configuration and are not already part of another Auto Scaling group
Your website is hosted on a fleet of web servers that are load balanced across multiple Availability Zones using an Elastic Load Balancer (ELB). What type of record set in Amazon Route 53 can be used to point myawesomeapp.com to your website?

Answer(s): A An alias resource record set can point to an ELB. You cannot create a CNAME record at the top node of a Domain Name Service (DNS) namespace, also known as the zone apex, as the case in this example. Alias resource record sets can save you time because Amazon Route 53 automatically recognizes changes in the resource record sets to which the alias resource record set refers.
- Type A Alias resource record set
- MXrecordset
- TXTrecordset
- CNAMErecordset
