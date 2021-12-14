# <B> AWS Solution Architect Associate (SAA-C02) </B>

### History
v1.0.0 - Dec 2020 - Publish story
v1.0.1 - Dec2021 - Review and revise content


# Elastic Cloud Compute (EC2) 
- Dedicated EC2 Instance Type
  - Dedicated Instance - Host machine hosting Dedicated Instance reserved for same AWS Account. Host machine can be shared with other non-dedicated instance from the same AWS Account. Reserved or On-Demand Dedicated Instance.
  - Dedicated Host - Dedicated host, control what EC2 instance can be launched, useful in case the licensing is host specific), VPC with Dedicated Tenancy
    - Instances in Dedicated can be moved to Shared by changing the Instance Placement Attribute & VPC Tenancy attribue. New Instance will be launched in shared tenancy however existing instance will required to be stopped to apply this change.
  - Default (shared) - multi-tenant EC2 shared running on same Host hardware.
 
- Placement Groups (supported by specific EC2 instance)
  - Cluster - Logical grouping of resources on a single AZ, used by High Performance application (HPE). Low Latency/High Network Bandwidth
  - Spread -  A spread placement group is a group of instances that are each placed on distinct racks, with each rack having its own network and power source. Spread across AZs in a region, Max 7 per AZ.
  - Partition - Spread across AZ. Logical grouping - think Kafka Partition.
- Auto Scalling Group 
  - Scale In (reduce instances) v/s Scale-Out (horizontal scale - multiple instance of same configuration)
  - Launch Configuration which AMI, Instance, launch Subnet, Security Group, Define ASG using Launch Configuration (Scale) like static, schedule based, on-demand like CPU/network traffic, Predictive based  (Machine Learning review scaling points to trigger auto scaling plan - scale out, cases where load can be predicated by algorithms rather manual approaches)
  - Termination Policy
    - Instance with oldest launch configuration
    - Instance that is close to next billing hour 
  - Cooling Period - default: 300secs. resource triggered cloud-watch alarm will cause instance scale out. Instance takes time to setup & finally help mitigate condition for trigger. So during this cooling period, ASG holds firing any additional alarm.
- Spot Instances
  - Put a Spot or Bid  Prices to launch Instance. Launched from unused resource pool. If the prices goes about spot price, the instance is terminated within 2mins.
  - Put a Spot Block to prevent terminate of instance for 1hr to 6hrs. This is expensive that spot instance but lower than on-demand instance price.
  - Define Spot Fleet - Pool containing combination of spot instance and optionally on demand instance.
- Hibernate: Save the RAM snapshot to root EBS volume during shutdown. EBS root volume should be encrypted to use Hibernate. During startup the ram snapshot is reloaded and thus instances are resumed in its processing. 
- Billing - seconds/hours/annual billing. windows EC2 hourly billed
- Service Limit: 20 EC2 per region
- Virtualization of EC2 using [XEN](https://cloudacademy.com/blog/aws-ami-hvm-vs-pv-paravirtual-amazon/) - sits on bare metal OS to create multiple guest OS running EC2
  - Hardware Virtual Machine (HVM) - Requires no OS modification, with enhanced hardware capability the HVM is as performant as PV, Cost of performance is due to virtualization call to bare metal resource. 
  - ParaVirtualization Machine (PV) - Guest OS running on PV has modified OS, efficient use of bare metal resource usage 
- Lambda - Biling compute (duration of 100ms) and memory used (MB) and AWS X-Ray for debugging Lambda and each operations, a separate Lambda is triggered such that scaled out/horizontally. Lambda provides default execution timeout = 900s/15mins, Per region Concurrency Limit = 1000, 
  - Environment variable can be passed to be used in Lambda. This value can be encrypted using AWS Managed CMK, Customer Managed CMK (additional permission needs to be provided to Lambda for key usage) or Environment value can be client encrypted and then decrypted inside the Lambda Code (called in-transit) using KMS option.

- EC2 Instance Metadata Service 
  - Access via v1(Request/Response API), v2 (session - requires PUT for getting session, more secured)  
  - Security: Only allows application running on that instance pull data as it runs service on *.254 (local link)
  - Type (https://168.254.168.254/latest/user-data & https://168.254.168.254/latest/meta-data)
    - Meta Data - Instance informtion like IP, security  group.
    - User Data - providing user data like script for installation/setup to be run on boot up.

- EC2 Instance States   - Pending (intermitent state before moving to Running), Running, Stopping (intermitent state before stopped or hibernating state before Stop State), Stopped, shuting-down (intermittent state before terminated), terminated (instance is terminated), rebooting (reboot state)
- Auto Scaling Group - Support adding Lifecycle hooks like Launch or Terminate. So before the Instance are moved in/out of ASG, lifecycle event hook can be register to Pend the Launch or Terminate until a action like send logs/metric using cloud agent. 

# Virual Private Cloud Network
- VPC Peering - 2 VPC peering in same account, cross region and across account allowed. Transitive Peering - VPC Peering
- Custom VPC
  - Creates - Network ACL (deny by default), Route Table, Security Group (inbound/outbound traffic allowed)
  - EC2 launched with Custom VPC does not get a Public IP.
- 5 addresses reserved per subnet i.e. .0 (network address), .1 (VPC router address), .2 (DNS address), .3 (AWS reserved), .255 (broadcast)
- Max Addresses - /16 (65536) to /28 (16).
- Network Interface
  - [Elastic Network Interface](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html) (ENI) - Low budget, Network Management or Separation (eth0/eth1 interface),  dual workload separation like PROD/DEV/DEV, Low Cost, High Availability using multiple interface.
  - Enhanced Network Types - Single Root IO Virtualization (SR-IOV), High Network IO, Two types: Intel Virtual Function Interface (old) 10G or EN adapter 20G, Low CPU Utilization, Available on certain EC2 instance type.
  - Elastic Fabric Adapter (EFA) - Network Device attached to EC2, High Performance, Machine Learning, OS-Bypass. Supported on Linux only.

- VPC Flow Logs - VPC/Subnet/Network Interface log can be sent to Cloud Watch or S3 bucket. Traffic generated to Route53/windows license server/user meta data/DHCP/Subnet-Reserved IPs not monitored.

- NAT - Network Address Translation 
  - For EC2 in private subnet to access internet for pull. 
  - NAT instance installed in public subnet.
  - NAT instance - NAT instance installed on EC2, capability based on EC2, part of security group, route table change, EC2 disable source-dest IP check
  - NAT Gateway - Managed service by AWS in within AZ, route table changes.
  
* VPC Endpoint 
  * Allows to create a private connection using amazon backbone network from VPC to the supported AWS Service without using using Internet/Internet Gateway/NAT Instance/Direct Connect/VPN Connection.
  * Define Endpoint Policy, by default all user are allowed to use endpoint. Service/Role policy attached to the service like S3 Bucket policy is different and will be checked during the usage. 
  * Two Types
    - Interface - Creates a ENI for AWS Service in your VPC that helps to connect using amazon internal network from VPC.
    - Gateway - Create a route entry for the selected subnet of VPC to allow access of AWS Service from VPC. Eg: S3, Dynamo DB
  
- Bastion Host
  - EC2 running in public subnet to access VMs in Private Subnet
   - High Availability:
     - Option 1: Configure Auto Scaling Group across multiple AZ to be run always. Use Network Load Balancer to ASG.  
     - Option 2: Run bastion host EC2 in ASG across AZ and attach ENI to active bastion host. Attach ENI to another EC2 using script upon downtime. Use of NLB is costly. This has downtime (failed healthcheck). 

- VPC Private Link 
  - Sharing or Exposing the AWS Service or MarketPlace Application hosted on AWS and running in a VPC to another VPC in the same account or customer account. Provies SAAS alike over Amazon backbone Network. (note - not the complete VPC but Service only)
  - Other alternate but not recommended due
    * Expose service using Public Internet - Security and multiple configuration like security group, WAF, NACL
    * Use VPC Peering - not scalable when there are 10/100s of VPCs to be linked to a single service provider VPC.
  - Usage of VPC Private Link - 
    - Service Consumer uses VPC Interface Endpoint to create a ENI in your VPC (Service Consumer). Service Consumer receives a private DNS (hosted zone) that gets attached to the subnet and thus used by instances launched in the subnet.
    - Service Provider creates VPC Endpoint Service in its own VPC using a Network Load Balancer. This NLB connects to multiple EC2/Target providing the same service or different services.
  - Similar setup can be used to exposed SAAS to on-premise using Direct Connect (again a private network setup i.e. non-public internet)

- Elastic IP 
  - Elastic IP is a public, static IPv4 address. 
  - Can be attached to EC2 or NLB/Bastion/NAT or Network Interface. Can be added to DNS Route table.
  - Per Hour billing if not attached to any instances, Reattach Cost > 100/month

* VPC Transit Gateway
  * Connects multiple VPCs in Hub-Spoke Model.
  * Different type of VPCs that can be connected to VPC Transit Gateway 
    * VPC connected through VPN - AWS Direct Connect Gateway
    * VPC in other AWS Accounts (using Resource Access Manager)
    * VPC in other AWS Region.
  * VPC Private Link is exposing a single service mode whereas VPC Peer is exposing the complete the VPC.
  * Support IP Multicast (not supported by any AWS Service).

* VPN Cloud Hub
  * Manage VPN connections between different on-premise and off-premise sites.
  * Works using Hub-Spoke model i.e. every site connected can talk to each other (alike VPC Transit Gateway model)
  * Use public internet, encrypted communication.

* AWS Direct Connect 
  * Private Link (does not use internet), dedicated, high bandwidth connection. 
  * Connection Topology: 
    * AWS DC using AWS Network Backbone connect to AWS Direct Connect Center
    * AWS Direct Connect (DX) Location host AWS Cage containing AWS Router and Customer Cage containing Customer Router. This is connected using Cross Connect cable. 
    * Customer Router is connected through a MPLS Private Link to Customer DC.

* egress Internet Gateway
  * IPv6 only. 
  * All functionality of NAT Gateway which only supports IPv4

* AWS Network Costs
  * Incoming network request data to EC2 is free. 
  * Network data transfer within same AZ using Private IP is free and cost increases with data transfer to
    * instance in same AZ using Internet/Public IP.
    * instance in different AZ referenced using Private IP v.s same instance referenced using public IP in different AZ.
    * instance in different VPC referenced using Private IP v.s same instance referenced using public IP in different VPC.


* Reader Reference:
   * VPN Connectivity - https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html

# Identity and Access Management
- Identity & Access Management to AWS Resource by User/Group/Policy/Roles. Support IAM for Federated Users (user outside AWS).
- AWS User can access using credential/MFA/access keys(Programatic access) 
- Federated users: Use corporate directory (like Microsoft AD) or Web identity (Cognito/Facebook) using SAML to access the AWS Service/Resources using Temporary Security Credential
  1.  Client connect to server supporting SAML based authentication
  2.  Server sends a SAML request token + Redirect URL to Identity Provider like facebook/google or corporate directory.
  3.  Identity Provider provides authentication window for client. Upon successful authentication, provides SAML response to Client.
  4.  Client send SAML response to server indicating autheticated & authorized for accessing Server.  
- Temporary Security Credential - functionality provided using AWS Security Token Service. Provide federated user a temporary access to AWS resources.
- AWS Organization -
  - Manage multiple AWS Account under one Root Account. Root account is the paying account for all AWS Account
  - Consolidated Billing - Consolidated usage, volume price discount thus reduced cost.
  - Hierarchical Categorization based on Organization Unit like Finance/HR/DEV/PROD and put 1 or more aws accounts or OU under it. 
  - Apply Service Control Policy like S3 access and assign it to AWS Account or to OU (multiple aws accounts assigned to OU). Service Control Policy is inherited by child nodes.
- AWS Resource Name (ARN) - unique identifier for AWS Resource Format: arn:partition:service:region:account_id:resource_type:/resource:qualifier
  - partition - aws/aws-cn/aws-us-gov
  - service - s3/rds
  - region - us-east-1
  - account_id - 12 digits
  - resource_type - table, user
  - resource - table name, user name
- Policy Evaluation
  - Explicit Deny - if no policy is assigned
  - Explicit Deny if there is Explicit Deny and Explicit Allow attached.
  - Allow - If union of Policy attach explicit allow access.
- Permission Boundaries -
  - Control the level of access to the user by setting permission boundary via Policy. 
  - So a user having Highest Access Policy, can now define a permission boundary to specific subset of the policy. This will limit the access boundary.   
- Power User - Access to all AWS Services access IAM 
- IAM Policy Types - Can be attached to User/Group/Role
  - AWS Managed - Templates provided by AWS, Read-Only
  - Customer Managed - Template created by Customer, scope to account across region
  - Inline Policy - Policy created directly for that user/group/role and is not shared. Ex: Special priviledges for User1. 


### AWS Resource Access Manager
  - Share AWS Resource with accounts or OU in aws organization or external account.
  - Create resource centrally and share access across multiple account. 
  - AWS Resources that can be shared - VPC, EC2, Aurora, R53 [etc](https://docs.aws.amazon.com/ram/latest/userguide/shareable.html).
  - When you share a resource with another account, that account is granted access to the resource and any policies and permissions in that account will apply to the shared resource such that IAM policy can be attached to reduce access to users in the shared account.
  
### AWS Single Sign-On (SSO)
- Manage single login to different AWS Accounts in AWS organization
- Can create user/group/policies.
- Can intergrate with business application like GitHub, ServiceNow etc. or any SAML based application.
- Can integrate with Active Directory like Microsoft.

# Simple Storage Service - S3
- Object based storage different from block (EBS) or file based storage (EFS)
- Durable (integrity of the data), Encryption at Rest & Transit, Available (access to the data), Scalable/Throughput, Global Scope, Access Control
- 3500 PUT/COPY/POST/DELETE, 5500 GET/HEAD operations per seconds per prefix. Can have unlimited prefix like bucket-name/folder1/file.png - here /folder1 is prefix. Limitation can come through KMS API call, a region specific hard-limit (5500, 10K, 20K)
- Store a single object from 0 byte to 5 TeraBytes. Largest Single Object Put is 5GB however use 100MB multipart upload or download using byte-fetch rule using SDK. Using AWS Console is 160GB.
- [Storage Classes](https://aws.amazon.com/s3/storage-classes/?nc=sn&loc=3) 
- [S3 Pricing](https://aws.amazon.com/s3/pricing/)
  1. S3 Standard
      - S3 API for object storage 
  2. S3 Intelligent-Tiering
      - S3 API for object storage
      - 2 Types of storage - Frequent & Infrequent Access
      - 30days - Object is moved to infrequent access storage
      - object monitoring charges
  3. S3 Standard-IA
      - Retreival fees for infrequent obj 
      - Lower costs  
  4. S3 One Zone-IA
  5. S3 Glacier 
      - Retrieval 1mins to 12hrs
        - Provisioned, Expedited - 1 to 5mins
        - Bulk Retrival - 3hr to 5hr
        - Standard - 5 to 12hrs
  6. S3 Glacier Deep Archive 
      - Retrival Time - 12h 
  7. S3 Outpost 
* S3 or Glacier Select - Running SQL query by retreiving sub-set of data w/o moving the complete data out of s3/glacier 
* S3 Transfer Acceleration - Transfer accelaration needs to be enabled at bukcet level which provides endpoint interface. Use AWS backbone network for faster cross-region transfers. 
* S3 Event Notification on S3 API calls to the bucket like Put/Get/Post/Restore from S3 Glacier/Replication can trigger a message to SNS, SQS or AWS Lambda. This is different from Cloud Trail support where you register Cloud Watch Event to trigger more actions.
* Server access logging - Tracks bucket/object request access, time, referrer, error code. 
* Restricting access to S3 Bucket using 
  * IAM Policy or User Policy
  
		{
			"Version": "2012-10-17",
			"Statement": [
				{
					"Sid": "ExampleStatement1",
					"Effect": "Allow",
					"Action": [
						"s3:PutObject",
						"s3:GetObject",
						"s3:ListBucket",
						"s3:DeleteObject",
						"s3:GetBucketLocation"
					],
					"Resource": [
						"arn:aws:s3:::examplebucket/*",
						"arn:aws:s3:::examplebucket"
					],
          "Condition": {
            "StringNotEquals": {
              "s3:x-amz-server-side-encryption": "aws:kms"
            }
          }
				},
				{
					"Sid": "ExampleStatement2",
					"Effect": "Allow",
					"Action": "s3:ListAllMyBuckets",
					"Resource": "*"
				}
			]
		}

    * Granting access to Bucket's   Object, check Resource.
    * Type of S3 access, Check Action. 
    * JSON policy can be attached to IAM User/Group/Roles.
    * Principal - AWS User/Account/Service or Entity
  * Bucket Policy - 
    * Allows to en-force policy at bucket level. 
  
		{
			"Version":"2012-10-17",
			"Statement": [
				{
					"Effect":"Allow",
					"Principal": "*",
					"Action":["s3:GetObject"],
					"Resource":["arn:aws:s3:::examplebucket/*"]
				}
			]
		}
    * JSON policy attached to Bucket
    * Access to Bucket, check Resource
    * Access to users/group/role, check Principal
    * Access to S3 API, check Action
    * Add optional Condition - like headers to be available in the request.  
  * Access Control List
    * Allows to en-force policy at bucket and object level through AWS console or XML.
  * Query Authentication Request or Pre-signed URL
    * Using IAM user having access to S3 object can generate a access id, secret key, token for temporary period.
* Strong Read Consistency Model after PUT/DELETE for new object and old object. Helpful for Datelake usecase.
* Encryption at Rest (disabled by default)
  * Server Side Encryption - S3 Managed (SSE-S3)
    * Managed by AWS internally and each object encrypted using different key.    
    * Put/Post request contains x-amz-server-side-encryption: AES256
  * Server Side Encryption - Customer Managed Key (SSE-KMS)
    * KMS used to store either AWS default or Customer generated Key
    * Additional Change for using KMS however gets a audit trail.  
    * Put/Post request contains x-amz-server-side-encryption: ARN of KMS Key
  * Server Side Encryption - Custumer Provided Key (SSE-C)
    * Every HTTPS request, client provides the key in the S3 request which is used to encrypt or decrypt the data.
  * Client Side Encryption
    * Client Encryption - Encypt at Client using Amazon Client  .
* S3 Object Lock (disabled by default)
  - Retention of Object from Deletion i.e. Write Once and Read Many (WORM) for Regulatory Requirement or Extra Protection from Deletion
  - Create S3 bucket with object locked enabled and bucket versioning enabled.
  - Every object put in the bucket by default does not get retention mode. For this behavior, S3 object lock needs to be defined with default retention mode and retention period (days to years).
  - Retention Modes
    - Governance Mode - Only grant user permission to delete/extend retention period.
    - Compliance Mode - Protected can't be deleted or retention period cant be changed by any user including root account.
  - Legal Hold Mode - Certain object cannot be deleted or overwritten until Legal Hold is removed by user having Legal Hold authroization.
* S3 access cross account
  * Use Bucket Policy for the S3 bucket through Programatic Access 
  * Access Control List for S3 Object for Programatic Access
  * Cross Account IAM Roles - Programatic and Console Access
    * Account should be part of the Consolidated Organizations for cross-account IAM role access 
    * High Level Steps for Cross Account Access (applicable for any AWS resource access, example - S3)
      - Development and Production AWS Account. Developer in Developer account needs access to S3 Bucket in Production Account.
      - In Production Account - Root User
        - create Cross Account Role and attach a Policy that provides access to resource.
      - In Development Account - Root User
        - Create policy that uses STS resource::AssumeRole to assess resource = Production Cross Account Role 
        - Attach the policy to the Developer Account user/groups.
      - Loging as Developer
        - Switch Account and provide - Production Account, Production Role -> Enter.
        - Should be able to see resource in Production Account as per the Cross Account Role policy.
      
* S3 URL Access
  * Path Style Request (close to deprecation): https://s3.Region.amazonaws.com/bucket-name/key name
  * Virtual Hosted Style Request: https://bucket-name.s3.Region.amazonaws.com/key name
* Service Limit - 100 S3 buckets per Account
* Transition Lifecycle Time Constraint 
  * Change storage class of your objects from S3 Standard storage class to STANDARD_IA or ONEZONE_IA storage after 30 days. 
  * No limitation applies on INTELLIGENT_TIERING, GLACIER, and DEEP_ARCHIVE storage class.
* Billing 
  - S3 Storage per GB
  - Retreival Charges from S3
  - Monitoring of Object - Inteligient Tier
  - Tag, Resource Definition on the Object
  - Transfer Acceleration - Upload file to S3 using Cloudfront
  - S3 API Usage

## Reference
* https://aws.amazon.com/s3/faqs/
* https://aws.amazon.com/s3/storage-classes/?nc=sn&loc=3
* https://aws.amazon.com/blogs/aws/amazon-s3-object-expiration/

 
# Route 53
* DNS Port used: 53
* Top Level Domain - .com, .co.in, .edu, .gov, 
* Second level domain name is .co from .co.in
* Internet Assigned Number Authority (IANA) controls the TLD uniqueness
* Domain Registrar: Example: Go Daddy, Amazon. Responsible for registering domain name (example: google.com) for assigned TLD.  
* InterNIC is service with ICANN responsible for ensuring domain names are unique.
* Every Domain Registrar provides information about registered domain name like  google.com
  
  * Start of Authority (SOA) is part of every registered domain Name Server
	
	> ns-1536.awsdns-00.co.uk. awsdns-hostmaster.amazon.com. 1 7200 900 1209600 86400
		
  * Name Server (NS) helps in converting domain name to IP address
		
		  ns-1536.awsdns-00.co.uk.
		  ns-0.awsdns-00.com. 
		  ns-1024.awsdns-00.org. 
		  ns-512.awsdns-00.net.

* Hosted Zone in Route 53 is like amazon.com. and this zone can contains multiple DNS records www.amazon.com, aws.amazon.com but not amazon.ca.
* Type of DNS Records
	- Record A -> address google.com to IP address 12.3.2.2
	- Alias -> use internal service of AWS like S3 or Cloud Front DNS name, Map to other services in different account by manual ARN entry, can be mapped to zone apex (example.com => ALB address)
	- CName Canonical Name -> google.com is same as m.google.com.

* Routing Option
  * Simple Routing - Multi Values - No Health Check - Round Robin
	52.56.53.233
	34.205.77.199
  * Multivalue routing - contains health check & IP is removed from publishing to the client if health check fails.
  * Weighted - 20, 80 i.e. % of request is sent to 1 DNS. 
  * Geo Location - Depending upon the request origination. US Request will be served by US IP. Geo Location can configured at continent or country level.
  * Latency - Depending upon latency of IP address, lowest would be returned to the client.
  * Failover - Define Primary & secondary. Upon Primary failure, secondary is used as routing option
  * Geo Proximity - Provide interface to create rule for routing based on user, resource and bias factor.
* Recursive DNS can be for TLD and can query other Recursive DNS server to finally reach to Authorative DNS.  Authorative DNS provides final resolution of DNS to IP address.
* Route 53 Resolver is regional service helps DNS resolution for AWS Direct Connect/VPN from on-premise through DNS Endpoint/Rules Forwarding and vice-versa.
  * [Before AWS Resolver] Route 53 has a security feature that prevents internal DNS from being read by external sources. The work around is to create a EC2 hosted DNS instance that does zone transfers from the internal DNS, and allows itself to be queried by external servers.
* Route53 does not support DNSSEC.

## Reference: 
https://aws.amazon.com/s3/faqs/?nc=sn&loc=7

# EBS 
* Scoped: AZ, mounted at a time to only one EC2, Used as Root or OS Device Mount. 
* Types: 
  * Solid State Drive - Random or Random IO
    * gp2 - default, 16K IOPS, 128-256MB throughput, single attach, boot volume, Low Latency Apps, Credit Model based IO proessing
    * io1 - IO Provisioned, 64K IOPS, upto 1000MB throughtput with Nitro EC2, single attach or mulit attach (availability specific region, nitro ec2 instance type), IO Intensive, Consistent IOPS rate.
    * io2 - IO Provisioned, 64K IOPS, Requires Nitro EC2, multi-attach (avilability across regions, nitro ec2), IO Intensive, Consistent IOPS rate, NoSQL, SQL Database
  * Hard Disk Drive - Sequential, Large Processing
    * st1 - Throughput Optimized, Big Data, Log Processing, warehouses
    * sc1 - Cold HDD, lowest cost storage

* Instance Store - Emphemeral Store
  * Data is preserved on reboots but lost all other action terminated, Hibernate
  * Instance is launched on same Host upon Reboot
  * Public/Private IP is preserved on instance reboot, only Private IP preserved on instance terminated/hibernate
  
* un-encrypted volume -> create snapshot -> copy snapshot with encryption option -> create AMI from encrypted snapshot
* Root EBS volume cannot be attached/detached however normal EBS volume can during Snapshot. 
* Approx 40 volume can be mounted per EC2

# EFS 
* Scope - Region however can be shared across region via mount
* Mount using NFSv4.1, multiple file access & locking of file provided by EFS.
* Can be accessed by mulitiple application or multithread application (parallelism)
* Cloud Trail - Monitor EFS API call
* Cloud Watch - Metrics

- Limits
  - per region 1000 EFS
  - 1 EFS can connect to 1000 EC2
- EFS Storage Class
  - General Purpose - Pay per GB, uses Default bursting mode
  - Infrequent Access - Cost Optimized, Pay for retrive/write to file. Life Cycle policy is Ma 90days.
  
- EFS Bursting Mode
  - Standard - 50 KB/s per GB storage per month
  - Max IO or Provisioned IO EFS Storage
    - Purchase additional IO irrespective of TB storage.
    - Price Unit: $6 per 50KB/s per GB per month.
    - Example: Default EFS storage provides 50MB/sec per TB i.e. 50 KB/sec per GB. So additional throughput 200 KB/sec per GB i.e. additional 150 KB/sec/GB per Month will cost $18 (150 additional + default 50)
  
- Billing is based on Storage (default) + Provisioned IO (as explained above)
- Life Cycle Management - Move infrequently accessed data using EFS-IA.

- Access Management
  - Use Security Group to decide the allow rules for EC2 to allow mount
  - Use IAM Policy to decide which EC2 within a fleet is allowed to mount
  - Use EFS Access Point to enable which IAM user to allow access the EFS. This would allow to use the Owner:Group:Others (Read-Write-Execute) policy permissioning on EFS.

# AWS Services

### AWS Cloud Front
- Content Distribution Network for caching content at Edge Location and is not the AWS AZ/Regions. Distribution - Name to CDN holding collection of Edge Location. Origin - Source for the content can be S3/EC2/Load Balancer/R53.
- Signed URL - 1:1 mapping to provide access to a single file.
- Signed Cookies - 1:N mapping to provide access to multiple files.
- Origin Access Identity - Create CloudFront user that only has access to S3. Cannot be used if S3 is as website endpoint.  
- Field Level Encryption for encrypting the data uploaded through cloudfront.
- Origin Access Protocol - Match Viewer - Matches protocol used by requester (HTTP/HTTPS) to be used by CloudFront for fetching from origin server.
- Lambda @ Edge 
  - Run the code closer to the user of your application across AWS region to reduces latency. Lambda (node/python) @ Edge must have all the functionality at edge location. 
  - Lambda get's triggered on following CloudFront event: viewer request (request received by cloudfront user ), viewer response (response sent by cloudfront to end user), origin request (request sent to origin server) and origin response (response received to cloudfront from origin server) 
- Geo Restriction - Do not allow certains geo-locale user to not access content
- Server Name Indication - Delivery content using your domain name instead of using cloudfront provided name.
- Security Features
  - OCSP Stapling - For Securre Communication, client needs to validate if certificate is legitimate/not-expired with CA. With this support, this is offloaded to Cloud Front
  - Perfect Secrecy Forwarder - use always a new, unique random session key for data encryption
  - SSL Session Ticket - Secure communication contains handshake, effort process between client-server to agree on communication protocol. To avoid same, cloudfront provides a session ticket containing connection protcol to the client which client can use it for henceforth connection to reduce the handshake computation.
- Use File Versioning for invalidating cache like image_1.png, image_2.png. Requires update to application.
- CORS Enabling: Enable CORS at Origin Server like S3 and additionally allow Cloud Front to allow CORS specific HTTP headers to be sent to origin.


### API Gateway
- Provides HTTPS endpoint that can run lambda/ec2/dynamo-db.
- Provides caching policy (TTL in Seconds), Serverless
- CORS (Cross Origin Resource Sharing) - one page can request resource from another page. In AWS - API Gateway/CloudFront/S3 has their own URLs and hence API Gateway needs to make CORS enabled to fetch resource from other Domain. This is done to prevent XSS (Cross Site Servce Side Script) Attack. 
  - S3 hosting a static website and named as example.com
  - webpage has script that references s3 resource named s3.com/image.png
  - Here browser/client as pre-flight request to check if origin: example.com can access another/cross site resource s3.com/image.png
  - Response to the pre-flight http request is to allow/disallow and after that client send the actual request on the resource.
- API Gateway needs enabling CORS policy. API Gateway does HTTP Option on resource. If Origin Policy is not allowed, then the error "Origin Policy Cannot be Read".
- Result Caching can be enabled with billing based on GB size
- Default Rate Throtling across APIs for Account - 10000 request per secs and Burst Rate (5000 per sec). Any additional client request about limit gets response HTTP Code 429 - Too Many Request wherein API Gateway Client SDK will automatically retry.
- API Key + Usage Plan can be used to defining throttling  
  - API Keys - Identifier to the client that accesses API or Method (GET/Post) in the API 
  - Usage Plans - Identifies the throttle to API or Method 
- Endpoint Types: edge-optimized (default, use cloudfront), regional (with region), private (using VPC endpoint as ENI)
- Can import Swagger API definition - Migration
- Some of the reason for using API gateway even through AWS Services (DynamoDB/S3) exposes API - https://aws.amazon.com/blogs/compute/using-amazon-api-gateway-as-a-proxy-for-dynamodb/


### Spot Instances/Fleet
- 90% discount, 

### AWS Simple Notification Service
- Provides publisher-subscriber model - FIFO (300msg or 10MB per sec) v/s Standary effort (nearly unlimited msg per sec) 
- Notification can be pushed to a Topic that is subscribed by multiple types of subscriber like SQS, SMS, Email, HTTP endpoint, Lambda.
- Provides Message Filter - Message Filter attached to SNS Topic can decide on routing of message to the selective subscriber(s).\
- https://aws.amazon.com/sns/features/
- Maximum message size - 256KB, higher message size possible by off-the-message store i.e. s3 upto 2GB and referencing it in the SNS message. Special extended java library usage required to use this capability.

### AWS Simple Queue Service (SQS)
- Producer/Consumer responsible for sending, picking and deleting the message from the queue. (Size: 256Kb), Retention: Default: 4days, Min: 1d, Max: 14days)
- Two Types 
  - Standard Queue (default)
    - Out of Order & Received More than once processing due distributed SQS Server design 
    - TPS - nearly unlimited processing
  - FIFO Queue 
    - Order & received only once
    - TPS  - 3000 (with batching)/300 (without batching) Message Processing per Second
    - Put a restriction alike blocked queue and hence low TPS. 
- Message group is logical segregation for a single physical queue, especially for FIFO type queue - order of processing is maintained whereas for Standard Queue recommendation is to generate unique Message Group Id.   
- Visibility Timeout - Time before the message would re-appear for consumption in the queue if not deleted by consumer indicating processed successfully. default - 30s, max: 12h, min: 0sec.
- Delay Queue - Queue level setting and the Message is not visible to consumer when first added. (default: 0s, max: 15mins)
- Message Timer -  Message level setting is not visible to consumer, overides the queue level delay setting (default: 0sec, max: 15mins).
- Dead Letter Queue - Producer/Consumer cannot process the message like message received with bad data & application throws exception thus causing message to re-appear, SQS can be configured to transfer the message from original queue to Dead Letter queue for debugging after certain operation try (in this case 'N' Receive Message call).
- Best Practices - FIFO 
  - Consumer should extend (if more processing time is required) or reduce/terminate (if the message processing fails) the visibility Timeout depending upon the processing state for a message using ChangeMessageVisibility API, VisibilityTimeout attribute. 
  - Consumer must use long polling to reduce frequent Get SQS calls and thus cost using ReceiveMessage (ReceiveMessageWaitTimeSeconds) attribute max time allowed 20secs. The Long Polling goes across all the SQS Server whereas Short Polling checks across few SQS server (based on weighted random distribution). 
- Review the queue resource requirement using queue attribute - ApproximateNumberOfMessages (total number of messages on queue), ApproximateNumberOfMessagesDelayed (total number of message in delayed state), ApproximateNumberOfMessagesNotVisible (totol number of message in invisible state). Ideally the count should be zero.
- SQS Extended Java SDK Library can be used to send messsages >256KB to 2GB. Uses S3 to store the message. 
- Reference
  - (JMS implementation for SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/getting-started.html]
  - (FIFO message consumption orderer by multiple consumer)[https://aws.amazon.com/blogs/compute/solving-complex-ordering-challenges-with-amazon-sqs-fifo-queues/]
    - A3, A2, A1 - unless batch of messages are deleted by the consumer, another message A4 if arrives will not be visible to available consumer
    - B3, B2, B1 and A3, A2, A1 - Two consumers can process message at a message group separation. Here An and Bn are two messages linked to Message Group A & B.
    - B1, A1 - are message from two message group, a single consumer will get both the message from different message group in a single batch fetch.  


### AWS Simple Work Flow (SWF)
- Task oriented work flow that includes human + application.
- Retention: 1year

### AWS Transcoder
- Transcode or Convert media to a format suitable for different devices like tablet, smartphone, TV etc.
- Lambda picks from S3, sents to transcoder and then stored on S3.


### AWS Kinesis
- streaming service like Kafka
 - Data Stream 
   - Similar to producer sends data to Kafka Stream (log data | video )
   - Retention - default 24hours, can be increased to 365days. Retention charges increases >24 hours
   - Each stream is made up of multiple shards. Each data record (message) sent to the data stream is mapped to a unique shard using the partition key present in the message and assigned by producer together with message byte data .
   - Each data record in the scope of shard is assigned a unique sequence number by Kinesis, 
   - There is Read/Write limit per shard and hence data stream limit is cummulative performance aggregation of all shards.
   - Consumer application like Spark/Machine Learning/Lambda will pull the data from stream for analysis and reporting
   - Reference: [Key Concepts](https://docs.aws.amazon.com/streams/latest/dev/key-concepts.html)
  - AWS Kinesis Data FireHose (Managed Service)
    - Provides ETL - Extract into Kinesis, transform using Lamda, Load in S3/Splunk/Redshift/API Gateway
  - Analytics 
    - Analytics service using Apache Flink that works with stream or Firehose.

### AWS Cognito - Identity Federation
- acts to provide a authentication & authorization service for accessing AWS resources using federated web identity provider like facebook/google/Amazon/SAML/OpenID OR in-built user management.
- application connects to AWS Cognito, Gets redirect URL to facebook, Receive response token, shares with AWS cognito, receives temporary authorization to AWS Services.
- Cognito - User Pool: Provides authentication (in-built) user authentication OR Federated Identities like Facebook/Apple.
- Cognito - Identity Pool - Provides authorization for accessing the AWS resources.


### Amazon FSx for Window
- AWS managed  file-storage service using window's SMB (Server Message Block) protocol used by windows application like Sharepoint, Active Directory, IIS in AWS.
- Provides support for AD user, access control, namespace, replication
- Alike EFS used for file-storage using NAS protocal and can used only with Linux/Unix EC2. 

### Amazon FSx for Lustre
- AWS Managed Lustre file server that is optimized for Big Data, Media Processsing, ML, Higher I/O throughput
- Integrates with S3. 
- Does not support Windows based application.

### AWS Direct Connect 
* Provide Private Connection for application to connect from on-premise to AWS cloud.
* Customer Gateway installed on AWS and Virtual Private Gateway on Customer Side.
  
  
### AWS Data Sync
- copy data 10x faster to S3/EFS compared to Linux copy tool between on-premise to aws cloud.
- On Premise (SMB/NFS) interfaced with aws data-sync agent and connect to aws data-sync agent in on-clound connected to either S3/EFS/FSx windows. 
- Provides data integrity rest & transit, encrypt in transit.
- Can be used for data replication between EFS to EFS.

### AWS Web Application Firewall (WAF)
- Web request are sent to WAF and rules are processed to either allow or reject the request before it is serviced by webserver/load-balancer/cloudfront. 
- Blocks with HTTP 403 response based on IP Address, Country Origin, HTTP Request Regex on HTTP Request, Cross Site scripting attack, SQL Injection attack.
- Can be used to prevent DDOS attack using rate-based WAF rules (number of request from IP > threshold for a period then automatically block address until rate is reduced).
- Support Geo-Location (allow/disallow) trafic + Match Rule (to exception certain allow/deny)


### AWS Shield
- Provide Layer 3 & Layer 4 protection from DDOS attack. Enabled by default. 
- Support AWS shield Advanaced as a paid service - Sophisticated & Larger attack.

### AWS Macie
- Machine learning and Natural Language Processing tool to distinguish, classify, protect the S3 object for Intellectual Property (IP) (code) & Personal Identifiable Information (PII) - Example - Email/SSN/Licences/CreditCare etc.
- Protect data leak & un-authorized access to S3.

### Amazon Athena
- Run SQL query on the S3 object. Use Athena define the Schema. 
- Serverless, Presto (SQL Query Engine)
- Storage format that is supported: JSON, CSV, Apache Parquet, Apache Avro, ORC
- Pay by amount of data scanned by query and hence represent data using column structure.


### AWS Support Plan
- Basic 
- Developer
  - System Impaired < 12hrs
  - General Guidance < 24hrs 
- Business, 
  - Production System Down - < 1hr
  - Production System Impaired < 4hrs
  - System Impaired < 12hrs
  - General Guidance < 24hrs
- Enterprise
  - Business Critical System Down < 15mins
  - Production System Down - < 1hr
  - Production System Impaired < 4hrs
  - System Impaired < 12hrs
  - General Guidance < 24hrs

### AWS Storage Gateway
Provides on premise application to use AWS storage option (S3) by providing multiple interfaces and without changing the application code.

- File Gateway
  - File Gateway provides a appliction, a NFS/SMB interface to store object in S3.
  - Support HTTPS proxy interface between on-premise and aws.
- Volume Gateway - Cached (frequently accessed) or Stored (complete)
  - Volume Gateway provides iSCSI interface to network access volume/block storage/direct attached volume/block storage. 
  - This iSCSI storage needs to be provisioned to volume gateway
  - Period snapshot of block storage is saved to S3
  - Support Secure Sockets (SOCKS5) proxy interface between on-premise and aws.
- Tape Gateway
  - Provides application a VTL iSCSI interface to store data asynchronously to S3.
  - Support Secure Sockets (SOCKS5) proxy interface between on-premise and aws.

### AWS No-SQL Server Service - Dynamo DB
* REST based AWS non relation managed database service
* Replicates across 3 AZ, SSD Storage, single digit ms latency
* Read Consistency Model to be selected by Application using Dynamo DB
  * Eventual consistency: Maximies read throughput however read may yield old version but a re-read within the next second would result in latest record.
  * Strong Consistency Read: Ensure all writes are completed and the next read provides the latest write.
* Atomic Consistent - Provide ACID properties when performing operations across multiple tables with single AWS Region & AWS account.
* Billing based - Read & Write throughput per table + Storage of Data + Data Transfer across region (replication if enabled using dynamo DB stream).
  - Write Capacity Unit - 1KB/Sec, Read Capacity Unit Strong Consistency - 4KB/sec, Eventual Consistency - 2 * 4KB/sec
* Dynamo DB Accelerator (DAX) in-memory cache solution, for application requiring single digit micro-sec latency. 
  - Billing per node (instance type) hour. 
  - Client code that create Dynamo DB object is changed with DAX object. Rest code remains unchanged.
  - Good: uses eventual consistency to fetch data from dynamo db
  - Not Good: write intensive application, app that requires strong consistency read (passes processing to Dynamo DB), app does not requires micro-latency. 
* Transaction Support (All or Nothing Task) - Financial (Credit & Debit type). Limits upto 25 Items/4MB data per transaction.
* TTL is for marking the item expired and after 48hrs of expiry, the table items would be purged from the table. 
  - Configure attribute to be used as TTL and store the EPOCH time signifing the expiring time in the item. 
* Partition is storage space and depending upon hash(partition key value), partition is choosed for storage.
* Partition Key of Dynamo DB for Performance
  * Partition Key acts as shard to distribute no-sql data across servers or Dynamo DB Partitions/AZs.
    - Partition Key value must be unique. Combine 1 or more column value to form a Primary Key.
    - Composite Key - Partition key + sort key 
      - Partition key value is still used to find the partition 
      - Sort Key is used for orderering the value with the same Partition Key value. This is not used for computing the Partition.
      - There is no upper limit on the number of distinct sort key values per partition key value. AWS will allocate the required space. 
  * Reference: 
      - [Dynamo DB Partition Text](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.Partitions.html)
      - [Dynamo DB Primary Key](https://aws.amazon.com/blogs/database/choosing-the-right-dynamodb-partition-key/)
* Maximum size 400kb - includes Key + Value.
* Provisioned mode (default) and On Demand Mode pay per request + data storage & backup, higher cost per request, use when traffic is uncertain/startup.
  * Auto Scaling Policy for Table in Provisioned Mode. Specfy Read and Write Capacity range when the table utilization hits utilization rate %. 
* Backup & Restore - Does not impact performance/scalability (alike RDBMS), restore can be done in same region.
* Point (or continous) in Time Backup - Stores data upto 35 days. Latest restorable 5mins. functionality not enabled by default.
* Streams - Dynamo Stream contains sequence, time-log of stream records. 
  - Each stream records is either create/Update/Delete in global database. Group stream records are called shards. 
  - Each stream records has 24 hours expiry. 
  - Can be used for cross region replication, attach lambda function, perform analytics/search.
* use Global Table Replication for DR, Read Replicas cross regions. 
* Security 
  - Encryption at Rest using KMS
  - Use of IAM Role/Policy to access Dynamod DB/Tables or DAX, Fine grain access to control at the level of attribute (column) or item (Row),
* Support exposing it as VPC endpoint to EC2, access to Dynamo DB using VPN/DirectConnect, Cloudtrail & Cloudwatch integration support.
* ProvisionedThroughputExceededException - Amount of Request Raate on Partition is High. Application will have to retry using exponential backoff strategy.
* Dynamo DB Global Tables - Multi-Master Replication, application can do local read/write in their region hosted global table, Conflict Resolution - Last writer win on reconcilation, Global Data table is eventually consistent. 
* Example of Local Secondary Index (https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/LSI.html)
  * Table defines Primary Key and optionally sort Key. Sort key is not secondary index.
  * Secondary Index is defined to represent the same primary-key indexed data in a differnt sort order or form that can be used by a specific query on the table.
  * Secondary Index uses Primary Key as base table information to populate the data but sorts the data using secondary index i.e. another key.
  * Must be created at the time of creating base tables. Local secondary indexes can be add/deleted/altered later on.
* Example of Global Secondary Index 
  - Can be created later and the primary key is different from base table (ideally)
  - Can define similar sort key and can have multiple sort key definitions (like local secondary index) to it.
* Query v.s Scan - Provides 1 MB of page-size, before it provides the next set.
  - Query provides conditional scan using primary or composite or secondary key to reduce the number of items returned.
  - Scan returns complete set of records present in the table.

### AWS Redshift
- Online Analytic Processing (OLAP) - Available in Single AZ only. Refer How to Setup Multi-AZ and Multi Region AWS Cluster (https://aws.amazon.com/blogs/big-data/building-multi-az-or-multi-region-amazon-redshift-clusters/)
- Can replicate data async to S3 for DR - Cross Region Snapshot
- Node Type
  - Single Node - 160 GB
  - Multi-Node 
    - Master - Maintains connection with Worker, Receives queries and created and breaks the execution plan to be executed by the worker node
    - Compute - added on demand, responsible for query processing plan and sending result to master node for aggregation.
- Compression Technique - Column based, No Index or Materized View hence less space required 
- Result Caching for repeated queries - sub-second response time. 
- Backup 
  - retention period, default: 1d and max: 35d.
  - matain 3 copies - original, replica across compute node, S3
- Disaster Recovery uses Cross Region Replication to store the primary cluster snapshot to S3 based on hours or data policy.
- Billing - total number of hours per compute node, storage space from backup and n/w transfer withing VPC only
- Security - transit and rest encryption of data using Maanaged using KMS or CloudHSM.  
- Enhanced VPC Routing - Forces the UNLOAD/COPY operations traffic between Redshit Cluster and Data Repository (S3, EMR Cluster, Remote Host) through VPC. Can then setup VPC flow logs for monitoring.
- Enable Audit Logs - Monitors connections, users queries executed on Redshift Cluster and stored in S3.
- Redshift Spectrum - Execute queries on ExaByte of unstructured data present on S3 w/o need of ETL.
- SQL Database Query using AWS Console (Query Editor) or ODBC/JDBC client.

### AWS Auroro - Relation Database (RDS)
- Two Types - Performance/Resilience/features change added by AWS
  - Aurora MySQL - 
    - Performance - 5 Times than open source version
    - Read Replica - 15 vs 5 in open source
    - Recommended Storage Engine: InnoDB (Recovery from Crash Point)
  - Aurora PostgresQL,
    - Performance - 3 times than open source version
    - Read Replica - 15 v/s 1 in open source
- Storage: provision starts with 10G, auto-scale by increment of 10G upto 64TB auto, scale to 32vCPU, 244GB Memory
- Resilience - 2 copies across at least 3 AZ (total - 6 copies).
- Availability - Write allows with  failure of 2 copies, Read allows with 3 copies of read failure
- Data Integrity: Storage scan of error and repaired
- Serverless Support - for uncertains, infrequent, intermittent load from application, pay by invocation
- Read Replica Performance - Aurora v/s Open Source 
  - async replica delay ms v/s secs
  - impacts master/primary performance if read-replica enabled - Low v/s High.
  - replication - within region v/s cross region
  - Failover is automated
- Define Endpoint selecting DB2 instances like collating read-replicate to provide reporting, troubleshooting endpoint where few instance are set with higher debug information, performance endpoint where the few instances are setup with higher instance size.
- Built in Cluster Endpoint for Write Ops, Built In Reader Endpoint - for Read Ops.
- Aurora Parallel Query - split the computation load of a query at the storage level across multiple CPUs. Thiss is not load-balancing/spliting of multiple queries.
- Aurora or Serverless Single Instance - failover, in the same region with best effort v/s Aurora Replica/Serverless DR - failover changes the CNAME to another replicate in different AZ.
- Aurora Global Database - Multi-Region Aurora Database deployment with cross-region replication delay < 1s. RTO (Recovery Time Objective) = 1mins and RPO (Recovery Point Objective) = 1sec. Primary (region) active and can have 16 secondary replicated databases that can be used for read-scalability cross-regions.
  - Reference: https://aws.amazon.com/blogs/database/cross-region-disaster-recovery-using-amazon-aurora-global-database-for-amazon-aurora-postgresql/
- Aurora (MySQL and PostgresQL) supports IAM DB Authentication.
  - An authentication token is a string of characters that you use instead of a password. 
  - After you generate an authentication token, it's valid for 15 minutes before it expires. If you try to connect using an expired token, the connection request is denied.
  - Authentication is handled by AWSAuthenticationPlugin—an AWS-provided plugin that works seamlessly with IAM to authenticate your IAM users.

## AWS Relational Database Service - RDS
- Types Supported
  - Aurora Databases (My-SQL and Postgre-SQL)
  - MySQL
  - Postgre-SQL
  - Maria-DB
  - Sun Oracle
  - Microsoft SQL Server
- Limit on Database Instance - 40 per account however upto 10 instances for Oracle, Microsoft SQL Server. 
- Limit on Schema/Database per Instance - Oracle 1 database per instance, 100 databases per instance SQL Server.
- Enhanced Monitoring - 50 Metrics including slow query for the database performance.
- Delete Primary/Master db instance with Read Replicas other read replicas will be promoted and be the master. Breaks replication.
- Read Replica 
  - not available for Microsoft SQL Server (only cross-region). Rest RDS has read-replica available. 
  - Read Replica is available in another region with optional Multi-AZ support for DR - (all async replication even in DR setup).
  - Backup should be on to enable read-replica.
  - Can create read-replica of read-replica, should consider latency of async replication.
- Backups 
  - Automated Backup and Snapshot (can be shared) 
    - Backup enabled by default, takes a daily snapshot and then regular log transaction. 
    - Restore applies the latest snapshot and then applies the transaction. Recovery is at the level of secs.
    - Free s3 storage equaivalent to database storage.
    - Backup impacts RDS performance hence scheduled backup windown should be defined.
    - Retention of 1 to 35 days of database backup.
    - Restore a database gives a new endpoint name to the RDS.
  - Manual Snapshot 
    - Can retain snapshot even after deletion of database instances.
    - Initiated by end user.
- Restore 
  - Restore a database gives a new endpoint name to the RDS
  - Restore using Point in Time - Applies Latest Snapshot and then Day' transacton log to restore to precision of secs. 
- Security (applicable: Aurora and RDSs)
  - REST Encryption 
    - uses KMS-CMK or KMS-RDS(AWS Managed) for 
    - Encryption can be enabled at the time of instance creation
    - Snapshot, Backup of encrypted DB Instance is always encrypted
    - Limitation: Enable REST encryption of already created unecrypted instance - create snapshot, restore the snapshot to new instance using region-specific KMS key.  
- Scaling - https://aws.amazon.com/blogs/database/scaling-your-amazon-rds-instance-vertically-and-horizontally/
  - Vertical - changing instance type or storage. Downtime of single instance where multi-az - Standup is upgrade first thus reducing downtime.
  - Horizontal - provision read-replica,


### AWS Elasticcache
- Caching of frequently accessed SQL query. 
- Types
  - Memcached 
    - multi-threading, horzontal scalable, 
    - In Memory Object Caching
  - Redis 
    - more advanced datatypes  (leader board) - sets, list, hashes
    - Persistence - Snapshot, 
    - no multithreading
    - replication
    - multi-az support
    - Transaction, 
    - Pub-sub, geo-spatial, lua scripting
    - Key-Value store and cannot store Relation Data.
- Sits between application and RDS. Lazy Loading and Write Through Caching Strategy
  - Lazy Load - app ask data from cache, not found, app request from backend. Data is then written by app to cache.
    - can contain stale cache hence implement TTL, node failure does not harm however causes cache misses.
  - Write Through - every write operation is written to cache + RDS.
    - some cached data may not be used, cache is never stale, node failure scenario results in loss of cache.
  
  
### AWS Security Token Service
* Provides federated & trusted user through SAML authentication with a temporary authorized access to AWS Resource. 
* User need permission to request STS that provides/response with access id, secret key, token, expiration (few mins to hours) 
* Region agnostic service, provide region specific API for reduced latency.
* Assume Role API
  * Assume Role - IAM Role/User has permission to access STS for temporary credential access
  * AssumeRoleWithSAML - uses Corporate AD Federated user authentication to get a temporaty access to AWS service
  * AssumeRoleWithWebIdentity - uses AWS Cognito/Facebook for STS authenticates assess for temporary credential

### AWS Key Management Service - KMS
* Used to Generate, Store, Perform Crypto Operations like Sign/Verify & Encrypt/Decrypt.
* Type of keys generated Symmetric (AES-256) used by AWS Services and Asymmetric Key (RSA and ECC).
* Pay per KMS API call.
* Audit Cloud Trail and sent to S3.
* FIPS-140-2 Level2 - KMS, Level2 means shows evidence of tampering.
* 3-types Customer Master Key (region specific availability)
  * AWS Managed CMK - this is used by AWS Services like S3/EBS for encrypting data. AWS Service uses symtetric key and is account specific.
  * Customer Managed CMK - this is created and managed (rotation) by customer per account.
  * AWS Owned CMK - this is owned by AWS and used for cross account encryption. Is not visible to Customer.
* Custom Key Store - AWS Cloud HSM.
  * Master Key is stored in Cloud HSM, Non Extractable, Can be Deleted, Audit Trail of Key usage using CloudTrail, Customer has Complete control of Keys. 
* Encryption is limited to 4KB of data inside KMS.
* Applicaton perform decrypt/encrypt outside KMS using the data key generated for CMK. Called as Envelope Encryption using Customer Master Key - [Good Reference](https://lobster1234.github.io/2017/09/29/aws-kms-envelope-encryption/)
  * Customer provision a CMK (KMS ARN)
  * Authorized Application using CMK generates a Data Key (plaintext + encrypted blob/metadata) using KMS API. Encrypted metadata contains reference to the KMS CMK ID + Data Key. 
  * Authorized Application encrypts the data using the plaintext Data Key and stores the encrypted metadata + encrypted data. Application then discards the in-memory plain-text data key.
  * Authorized application retrieves the data key by sending encrypted metadata stored using KMS API. It returns the data key to be used for decryption.


### AWS Cloud Formation Service
- Code as a Infrastructure. Provision AWS and Third Party resources in order & predictable fashion. 
- JSON/YAML deployed to S3 bucket and picked up by Cloud Formation Serivce for provisioning. 
- Sections: Format, Description, Metadata, Parameter (custom value, env), Mapping (region specific mapping - us-east-1 use AMI1), Condition (circumstances the resources are created), Transform (uses existing code/reusable cloudformation/lambda as template), Resources (define the resource properties like EC2 instance requires AMI and Mandatory), Outputs (provide the resource description created by stack)


### AWS Beanstalk Service
- Select the type of application to be deployed, beanstalk service  will deploy the application stack.


### AWS Trusted Advisor Service
- Scans your AWS infrastructure against AWS best practices like 
  - Securiy - MFA, Public Snapshot, Bucket Permission
  - Cost Optimization - under-utilized aws resource 
  - Fault Tolerance - auto-scaling, health check
  - Performance - utilization 
  - Service Limits
  - 
### AWS Config
- AWS Config is a service that enables you to assess, audit, and evaluate the configurations of your AWS resources. 
- Config continuously monitors and records your AWS resource configurations and allows you to automate the evaluation of recorded configurations against desired configurations. 
- This enables you to simplify compliance auditing, security analysis, change management, and operational troubleshooting.

### AWS Global Accelerator 
- Global Accelerator Service is deployed on the Edge Location for Performance/Availability for local-global users. It uses Amazon Network Backbone to connect to AWS resources rather using multiple-ISP hops to reach to that AWS resource.
- Global Accelerator provides two static AnyCast IP (single IP and multiple routing servers) and 1 DNS. Each IP has its own network zone (HA)
- Global Acclerator 
  - defines Listeners like listener1 - {port, protocol}.
  - each Listener will be mapped to 1 or many Endpoint Group. Endpoint Group is per Region. There is Traffic Dial (% traffic) for each listener traffic across endpoint group.
  - Each Endpoint Group maps to Endpoint (EC2/Load Balancer/ENI) and this defines affinity.

### AWS Elastic Load Balancer
- Application Load Balancer - 
  - HTTP/HTTPS traffic, Layer-7 or application-aware
  - ALB defines listener containing protocol-ports and rules (http header) that defines which target group the request should be redirected for processing.
  - Each Target Group contains targets of EC2 | Ips | Lambda.
  - ALB must be enabled in the subnet where the target group are defined. 
  - Support for Weighted Target Group (NLB does not have weighted target group)
- Network Load Balancer
  - Layer-4, network-aware IP/Port, millions per secs
  - Need to define Target Group.
  - Allows to attach/define Elastic IP (static public IP) per listener which can then be added to Route53.
- Classic Load Balancer - round round
  - Uses layer-7 function like sticky-session, x-Forwarded (source ip is stored in the HTTP header)
  - can be used for Layer-4
  - simple round-robin routing
  - Need to provide EC2/Endpoint directly
- Sticky Session - Enables to have user session routed to same EC2 or target group (ALB)
- Cross zone load balancing - enables ELB to send traffic across AZ EC2. Applicable for Classic Load Balancer only whereas in ALB, ALB must be defined in all the AZ where Target Zone are defined.
- Path Pattern - Using Application Load Balancer, can send traffic to target group.
- Relationship
  - Single Target Group can have linked to ASG | IPs |Instances. 
  - ALB/NLB can define multiple Target Groups
  - Each ALB/NLB can have mulitple Listeners
- HTTP 504 - Gateway Timedout if the application is having the issue i.e. Endpoint  EC2/Database/Webserver.
- Security Features
  - Perfect Secrecy Forwarder: safeguard eavesdropping of encypted data by use of unique random session key.
  - Server Orderer Preference: Enforces recommended cipher usage by client.
- Enable Access Logs - Default disabled. Provides IP, Latency, Response to be sent to S3. 


### On Premise Services from AWS
- services provided by AWS that can be run to migrate the services like database/server to-from on-premise and off-premise. 
  - Database Migration Service 
    - Migrate Database of RDBMS/Data warehouse/No-SQL database. Perform migration between any combination of on and off premise.  
    - AWS Schema Conversion Tool for Heterogenous Migration (source and destination database are different MQ SQL to Oracle)
  - Server Migration Service - VM Import/Export
  - AWS Application Discovery Service - virtual appliance, Installs on HyperVisor that gather deployment + dependency map of the on premise data center, Encrypted information helpful for migration.
  - Amazon Linux 2 ISO - This can be installed on Hyper Visor VM
- helpful in setting up DR.


### AWS Active Directory Service
- Active Directory helps to create users/group/policies. Can be accessed uses LDAP (Lightweight Directory Access Protocol) using NTLM/Kerberos 
- Types
  - Microsoft AD as Managed Service in Cloud 
    - multi-AZ Domain Controller setup, Backup/Restore, Patching
    - single tenant, 
    - access AWS resource like console, ec2 using corporate credential - Single Sign On
    - Use AD Trust to Extend AD to the on-premise application. 
    - Customer Responsible - User/Groups/Policies, Supports AD Federation (AD Trust)
  - Simple AD
    -  Standalone AWS Linux-Samba Active Directory–compatible server
    -  Small - 500, Large - 5000
    -  AD Trust is not supported
  - AD Connector
    - To use the On-Premise Microsoft AD service for accessing the AWS Resource.
    - Proxy installed in AWS for redirecting directory requests to your existing Microsoft Active Directory without caching any information in the cloud.
  - AWS Cognito User Pool 
    - application talks to AWS Cognito User Pool which in-turn may connect to Web based Identity Provider (facebook, google).
    - Helps provide a Active Directory and provides feature like sign-up and sign-in w/o using the web based identity provider.


### AWS Cloud Directory
- Provides Active Directory type like storage which used for application requiring high read throughtput.
- Cloud Directory is optimized for multi-dimensional, hierarchical data for application HR, course catalogs, device registry and network topology. 
- Customers can build different dimensions of data using Schema facets to define the objects within these dimensions (such as employees, devices, locations). 
- Cloud Directory has algorithms and APIs that are purpose built to traverse these hierarchies and collect information along the paths in an efficient manner.
- Cognito User Pool can be used as Cloud Directory


### Amazon Elastic Map Reduce
- EMR provides Petabyte scale data processsing using Apache Big Data application for half the cost v/s on-premise. Runs Apache Spark 3-times faster than standard installation.
- EMR sets up cluster of nodes in hub-spoke model. Node is EC2 instance and has assigned role in cluster. 
  - Master - Controls the cluster and talks to core and task nodes
  - Core - Stores the data (HDFS) and used as processing node. EMR has atleast 1 Core Node.
  - Task Node - Optional, used as a processing node but never stores the data.
- EMR Master node stores the log data at /mnt/var/log and hence its failure can loose log data. Configure EMR Master node to archive and send log data periodically at 5mins duration to S3. This should be done at the start of the EMR cluster setup.

### AWS System Manager
- AWS App Config
  - capability of AWS Systems Manager, to create, manage, and quickly deploy application configurations
- AWS Parameter Store
  - provides secure, hierarchical storage for configuration data management and secrets management.
  - can store secrets, connection string, licence, password
- Operational Management
- AWS Resource Group
  -  Grouping or organizing the AWS resources based on purpose 
     -  Group all frontend related AWS resources like EC2, ALB, EBS
     -  Group all resources used for DEV, Test and Staging
  -  Helps (operational management/monitoring)
     - Perform operations/actions on AWS resource groups like Upgrade/patch all AWS resources part of DEV resource group
     - View AWS resource insights & configuration as a single page
   - Grouping using
     - Query with help of tags assigned to resource
     - Resources provisioned from AWS Cloud Formation stack 

### AWS OpsWorks
- AWS OpsWorks is a "configuration management" service that provides managed instances of Chef and Puppet. Chef and Puppet are automation platforms that allow you to use code to automate the configurations of your servers. 
- OpsWorks lets you use Chef and Puppet to automate how servers are configured, deployed, and managed across your Amazon EC2 instances or on-premises compute environments. 
- Cloud Formation is Configuration Provisioning (Infrastructure Provisioning) where OpsWork Configuration Management on an already provisioned Infrastructure.

### AWS Rekognition
- Deep Learning that Identify objects, people, text, scenes and activities in images and videos (can be stored on S3)
- Facial analysis, motion detection, search capabilities.
- Custom Model development by supplying Labeled Images/Video.

### AWS GuardDuty
- Threat detection service that continuously monitors for malicious activity and unauthorized behavior to protect your AWS accounts, workloads and data stored in Amazon S3. 
- Service uses machine learning, anomaly detection, and integrated threat intelligence to identify and prioritize potential threats. 
- With the cloud, the collection and aggregation of account and network activities is simplified, but it can be time consuming for security teams to continuously analyze event log data for potential threats.
- Analyzes tens of billions of events across multiple AWS data sources such as AWS CloudTrail event logs, Amazon VPC Flow Logs, and DNS logs.
- Alerts are actionable, easy to aggregate across multiple accounts, and straightforward to push into existing event management and workflow systems.

### AWS Inspector 
- Vulnerability assessment tool is runs on Network Reachability rule package (does not require Agent to be installed) and Host Assessment rule package for EC2 instance.
- Host Assessment requires Agent to be installed on EC2 that reports the Host Configuration (including application installed) and matches with known security threat - CVE, CIS. 

### AWS Elastic Container Service (ECS)
- Docker based managed service, deployment driven through task definition files similar to docker compose definition contains additionally AWS IAM role, VPC AZ requirement, EBS/Instance/EFS storage definition.
- Support Replica/Deamon Deployment of Task (or Docker Service)

### AWS Fargate
- Serverless, Docker Deployment, must define CPU, Memory for the Task deployment

### AWS Cloud Trail
- Actions from user/group/roles/services through API/CLI/Console on AWS resource are recorded as cloudtrail events.
- Default: use Event History, retention: 90days, enabled default upon AWS account creation.
- Cloudtrail Event for Governance/Compliance - Create trail and record to S3 (default SSE-S3 encryption, can use SSE-C) and published rate of 5mins.
- Creation of Trail
  - AWS CLI/SDK - Create region specific trail and does not record event of AWS Services that are region agnostics (Route53, IAM, CloudFront). Need to explicitly specify option that enables all region event recording and include global services. 
  - AWS Console - Creates trail that is region-agnostic. Region agnostic services are recorded with US-East(North Virginia).
- Trail Record Type
  - Control Plane - Management Event (default)
  - Data Plane - Data associated, higher cost of recording

### AWS Cloud Watch
- Monitor Disk Utilization, CPU and Network In and Out Packet are stored in CloudWatch Log Group (default: indefinite retention period) with frequence (default: 5mins)
- Cannot monitor - Memory Utilization, Disk Swap/Page/Space Utilization. Need to write custom script and install Cloud watch agent on EC2 to send metric to Cloud Watch.
- Use Cloud Watch alarm for any metric anomaly by sending a SNS notification (Eg: CPU utilization > 90% send SNS notification - only SNS, no other support)
- Note: Cloud Watch Event/Event Bride - Used for sending notification especially for AWS Services (Eg: EC2 instance state change execute Lambda/SNS/SQS/Kinesis/Firehose/CloudWatchLog/Step Function and more).


### AWS Backup 
- Managed cloud Backup & Restore service for EBS/EFS/DynamoDB/EC2/Storage Gateway/RDS
- Supports Incremental Backup to the Storage Vault. Pay only for storage.

### AWS Device Farm
- Test the mobile app on multiple AWS hosted mobile devices.  

### AWS Control Tower
- Help setting up multiple-aws account using AWS organizations, user identities provisioning, single sign on integration, centralized logs management
- Adding pre-selected GuardRails for Compliance, Operations,

### AWS Paraller Cluster
- Setting up High Compute Cluster on AWS account using simple file that provision all resources.

### AWS Billing
- AWS Consolidated Billing - 1 Payer (Master) can link to multiple AWS Accounts like Dev/Test/Production

### AWS Cost allocation Tag
- Assign tag for calculating the operating cost

### AWS Budgets
- Create estimate budget for month, quartely, yearly and send alert using SNS topic if the cost or usage exceed budget
- Create multi-dimension dashboard tag/service/account for alert on budget rise.

### Cost Explorer
- Cost of utilziation of service for last 13 months, provides fore-cast for next 3 months

### AWS WorkDocs
- Content Management and Sharing System alike sharepoint. 
- Billed based on storage and number of registered user

### AWS MQ
- Managed message broker service for Rabbit and Apache MQ
- Use Industry Standard API - JMS/WebSocket.

### AWS Step Function
- Execute Lambda in business critical workflow flow across multiple AWS Services.
- Each step output becomes input to another function.

### AWS Snowball v/s Snowmobile
- Snowball - 50TB/80TB variation, rugged devices.
- Snowmobile - 100 PB Transfer, recommend if data >= 10PB (1000 TB x 10) else use multiple snowmobile devices. 

### AWS Firewall Manager
- Centralized security management service that can configure and publish NACL, Security Groups, WAF Rules, Macie DDoS for AWS organizations.

### AWS Glue
- Serverless ETL for discover, prepare and load data for analytics, ML. 
- AWS Glue Catalog for searching, AWS Glue Studio to monitor ETL pipleline, AWS Glue Brew for Data scientist.

### AWS Neptune
- Graph database used for highly connected datasets like social networking that can help query node-relationship

### AWS X-Ray 
- Collects traces from application to create service map to identify issues defect/optimization.
- By default supported by Lambda Function, by enabling the X-Ray trace.
- Other application can use X-Ray SDK for intercepting the request/response and forwarding the stream to X-Ray Service.
- AWS Service as in-built X-Ray support and hence application can send request with x-ray trace header to ask these service to send traces to X-Ray. Example - Lambda, ELB, BeanStalk, EC2, API Gateway. 

### High Performance Compute (HPC)
  - Data Transfer - Snow Mobile
  - Compute - EC2, Spot fleet, Placement Group
  - Network - Elastic Network Adapter, Elastic Fabric Adapter 
  - Storage - EBS (16K gp2, 64K IOPS io1/2), Instance Store (million of IOPS), Network based like S3, EFS, FSx 
  - Orchestration - AWS Batch

# Whitepaper/Reference
* [RDS Sharding](https://aws.amazon.com/blogs/database/sharding-with-amazon-relational-database-service/)
  * Horizontal Partition of the Table Data. This is differernt from Clustering or Replication used as a scale out strategies.
  *   Refer section: Data partitioning and schema design.
* [Envelope Encryption using Customer Master Key](https://lobster1234.github.io/2017/09/29/aws-kms-envelope-encryption)
* [Security Assertion Markup Language (SAML)](https://auth0.com/blog/how-saml-authentication-works/#How-does-SAML-Authentication-Really-Work-)
* [Disaster Recovery Metrics](https://www.msp360.com/resources/blog/rto-vs-rpo-difference/)  
  * Recovery Time Objective (RTO): how quickly in time the service needs to be recovered following a disaster to maintain business continuity.
  * Recovery Point Objective (RPO): how much time can occur between your last data backup and a disaster without causing serious damage to your business.
* [CIDR Worksheet](https://cidr.xyz/)
* [Cross Organization Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) 


# FAQ
- Adding a read replica on its own won't solve your problem, you would need to alter the code for Magento to use the read replica (which was not in the offered options). Multi-AZ is a reliability technique not a performance technique. The best answer available is to migrate the database to Aurora which has superior Read performance due to its design. Implementing ElastiCache, is relatively easy and will also offload some of the Read traffic.
- VPN Connection requires "Customer Gateway" and "Virtual Private Gateway" for encrypted connection between VPC and On-Premise Network 
  1. Create Customer Gateway Resource within AWS containing on-premise information i.e. on-premise router Public IP address and type of routing (static/dynamic). 
  2. Create Virtual Private Gateway within AWS and attach to the VPC to be made part of VPN access.
  3. Create a VPN and attach Customer Gateway + Virtual Private Gateway.
  4. Download the Configuration file to be shared with On-Premise network engineer. This contains the AWS public tunnel IPs, shared secret, VPC details to be loaded in the on-premise router for VPN connectivity.
[Illustrated Diagram](https://udemy-images.s3.amazonaws.com/redactor/raw/2018-10-27_22-45-01-dbcb3de60063eaba73e8d2d12c61d6dc.png) 
- "Direct Connect Gateway" and "Cross Connect" are both Direct Connect related terminology and have nothing to do with VPNs.
- VPC Flow Logs can be created at the VPC, subnet, and network interface levels.
- Stateless Web Server Design - ElasticCache, RDS for Structured, Dynamo DB for unstructured. ELB is part of the state-full service delivery. 