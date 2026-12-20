# SAP-C03 exam-guide gap questions

source: Claude-written SAP-C03 new-topic bank (2026-10-14, unofficial)
url: banks/2026-12-20-claude-sap-c03-guide-gaps.md
version: SAP-C03

These 30 original scenario questions were written on 2026-12-20 by Claude against the published SAP-C03 exam guide, to cover skills the guide added that the earlier banks did not ask about. They are not official AWS content; verify service details against the current AWS documentation. Multi-select questions say "Select TWO". Answers are in the table at the end.

## Cloud-native design & implementation

1. A fintech company is running out of private IPv4 space, so it builds its new application subnets as IPv6-only subnets in a dual-stack VPC in eu-west-1. The instances in these subnets must call a payment partner's API that is reachable only over IPv4, and they must download patches from repositories on the IPv6 internet. Security requires that the network path itself does not allow any host on the internet to open a connection to these instances, independent of security group rules. The VPC already has NAT gateways in dual-stack public subnets. Which combination of actions meets these requirements? (Select TWO)
   A. Add a ::/0 route from the IPv6-only subnets to the internet gateway and restrict inbound traffic with security groups
   B. Enable DNS64 on the IPv6-only subnets and route 64:ff9b::/96 from those subnets to a NAT gateway
   C. Add a secondary IPv4 CIDR block to the VPC for these subnets and route 0.0.0.0/0 from them to a NAT gateway
   D. Add a ::/0 route from the IPv6-only subnets to an egress-only internet gateway created in the VPC
   E. Create a Route 53 Resolver outbound endpoint that forwards the partner's domain to an IPv4-only DNS server

2. A media company serves its web application through an internet-facing Application Load Balancer with the ipv4 address type in three public subnets. The targets are EC2 instances with IPv4 addresses in private subnets. Mobile carriers in two of its markets now give handsets IPv6-only addresses, and those users see poor latency through carrier translation. The company must accept native IPv6 clients, keep existing IPv4 clients working, and leave the targets unchanged this quarter. Which solution meets these requirements?
   A. Add IPv6 CIDR blocks to the load balancer subnets, set the ALB to dualstack-without-public-ipv4, and route ::/0 to the internet gateway
   B. Add IPv6 CIDR blocks to the load balancer subnets, set the ALB to dualstack, and route ::/0 to an egress-only internet gateway
   C. Add IPv6 CIDR blocks to the load balancer subnets, set the ALB to dualstack, and route ::/0 to the internet gateway
   D. Add IPv6 CIDR blocks to the instance subnets, assign IPv6 addresses to the instances, and publish them as AAAA records in Route 53

3. A defence manufacturer must run Kubernetes workloads inside a plant network that is permanently air-gapped: policy forbids any network connection from the plant to an AWS Region. The platform team already uses Amazon EKS in the cloud and wants the same Kubernetes distribution, with AWS support, on the VMware servers it owns in the plant. The team accepts that it will operate the cluster lifecycle itself. Which option meets these requirements?
   A. Amazon EKS Hybrid Nodes, with the plant servers joined to an EKS cluster in the nearest Region
   B. Amazon EKS Anywhere with an Enterprise Subscription, with clusters operated on the plant's servers
   C. Amazon EKS on AWS Outposts, with an Outposts rack installed in the plant's server room
   D. Amazon EKS Distro, installed and upgraded on the plant servers with open-source cluster tooling

4. A retailer runs 40 Kubernetes clusters on its own servers in two data centres, which connect to AWS over redundant Direct Connect links. The servers have four years of useful life left and the company will not buy or lease other hardware for these workloads, which must stay on premises to be close to store systems. The platform team of three spends most of its time patching and upgrading Kubernetes control planes. It wants AWS to host and manage the control planes and wants to use EKS add-ons and access entries as it does on its cloud EKS clusters. Which solution meets these requirements with the LEAST operational overhead?
   A. Amazon EKS Anywhere on the existing servers, covered by an EKS Anywhere Enterprise Subscription
   B. Amazon EKS on AWS Outposts racks that are installed beside the servers in both of the data centres
   C. Amazon EKS Connector, with every one of the existing clusters registered to Amazon EKS in the Region
   D. Amazon EKS Hybrid Nodes, with the existing servers joined to EKS clusters in the Region

5. A SaaS workflow-automation vendor lets each of its 6,000 tenants upload small scripts, which one shared Lambda function behind Amazon API Gateway executes. A penetration test showed that a script could read files left in /tmp by an earlier invocation for a different tenant. Compliance now requires that an execution environment is never reused across tenants. The team of five does not want to deploy, or route requests to, per-tenant resources. Which solution meets these requirements with the LEAST operational overhead?
   A. Create a new function with tenant isolation mode enabled and pass the tenant ID on every invocation
   B. Publish one version and alias of the function for each tenant and invoke the alias of the calling tenant
   C. Assume a tenant-scoped IAM role with session tags inside the handler at the start of every invocation
   D. Enable Lambda SnapStart on the function so that each invocation resumes from the same clean snapshot

6. A sports media company must push live score updates to as many as 800,000 concurrent browser and mobile clients. Each client subscribes to the matches it follows, and backend services publish about 50 updates each second over HTTP. Clients sign in with an Amazon Cognito user pool. The team of four developers wants no servers to operate and does not want to store connection IDs or write its own fan-out code. Which solution meets these requirements with the LEAST operational overhead?
   A. An API Gateway WebSocket API, a DynamoDB table of connection IDs, and a Lambda function that posts each update to every connection
   B. An Application Load Balancer in front of ECS tasks that run a WebSocket server backed by ElastiCache pub/sub
   C. An AWS AppSync Event API with a channel namespace for matches, Cognito authorization, and publishing over HTTP
   D. An API Gateway HTTP API behind CloudFront with a one-second cache, which every client polls for the latest scores

7. A medical-imaging startup hosts a segmentation model on Amazon SageMaker AI. Clinics upload scans of 300 MB to 900 MB at unpredictable times, about 200 scans a day and almost all in office hours. Each inference takes 10 to 25 minutes on a GPU instance. A result is needed within one hour of each upload, the clinic application must be notified when it is ready, and the company does not want to pay for GPU instances overnight. Which inference option meets these requirements?
   A. A real-time inference endpoint with target tracking auto scaling on invocations per instance
   B. An asynchronous inference endpoint with Amazon SNS notifications and scaling to zero instances
   C. A serverless inference endpoint with provisioned concurrency that is scheduled for office hours
   D. A batch transform job that EventBridge Scheduler starts every night over the scans uploaded that day

8. A logistics company processes supplier orders in six steps that are all Python code in AWS Lambda: validate, reserve stock, charge, wait up to five days for the supplier to confirm, then ship and notify. Today a DynamoDB table and SQS delay queues track the state of each order, and this custom state code causes most incidents. The eight developers want the whole workflow written as ordinary Python that they test with pytest, with no separate workflow definition language, and they want no compute charge while an order is waiting. Which solution meets these requirements?
   A. An AWS Step Functions Standard workflow that uses a task token to pause for the supplier confirmation
   B. An AWS Step Functions Express workflow that API Gateway starts synchronously when an order arrives
   C. An EventBridge Scheduler one-time schedule for each order that invokes the function again after five days
   D. A Lambda durable function that runs each stage as a step and uses a wait for the supplier confirmation

## Security, compliance & governance

9. An insurer runs 350 Linux servers in two colocation sites. The servers upload claim files to Amazon S3 and read parameters from AWS Systems Manager Parameter Store. Every server already holds an X.509 certificate that the company's private certificate authority issues and renews every 30 days. An audit found IAM user access keys in configuration files on these servers, and policy now forbids long-lived AWS credentials outside AWS. The company has no OIDC or SAML identity provider for workloads. Which solution meets these requirements with the LEAST additional infrastructure?
   A. Register the company CA as an IAM Roles Anywhere trust anchor and run the credential helper with each server's certificate
   B. Create an AWS Private CA to issue the server certificates and register it as an IAM Roles Anywhere trust anchor
   C. Deploy an OIDC identity provider for workloads on premises and call AssumeRoleWithWebIdentity from each server
   D. Call AWS STS GetSessionToken from a scheduled job on each server and give the applications only the session credentials

10. A bank's batch servers in an on-premises data centre obtain temporary credentials through IAM Roles Anywhere with certificates from the bank's own certificate authority. One trust anchor and one profile serve 120 servers and three IAM roles. The private key of one server has been stolen. The security team must stop that certificate from obtaining credentials while the other 119 servers keep working, and must make sure that in future a server can assume only the role meant for its own server group. Which combination of actions meets these requirements? (Select TWO)
   A. Import the certificate authority's updated certificate revocation list into IAM Roles Anywhere
   B. Disable the trust anchor in IAM Roles Anywhere until the stolen certificate reaches its expiry date
   C. Add conditions on aws:PrincipalTag/x509Subject/CN to the trust policy of each of the three roles
   D. Publish the revocation through the certificate authority's OCSP responder and CRL distribution point
   E. Reduce the session duration in the shared profile to 15 minutes for all three of the IAM roles

11. A platform team operates 70 Amazon EKS clusters with Linux EC2 managed node groups across 12 accounts, and it replaces each cluster with a new one at every Kubernetes upgrade. Twenty-five applications each need their own least-privilege IAM role, and long-lived access keys are forbidden. Today every new cluster needs a new IAM OIDC provider and an edit to the trust policy of all 25 roles, and two roles have reached the trust policy size limit. The team wants roles that work on any cluster with no trust policy change. Which solution meets these requirements?
   A. Keep IAM roles for service accounts and trust a wildcard OIDC provider ARN in each role's trust policy
   B. Create the 25 roles again for each new cluster from a CloudFormation StackSet at cluster creation
   C. Install the EKS Pod Identity Agent add-on and create a Pod Identity association for each service account
   D. Keep IAM roles for service accounts and give every new cluster the OIDC issuer URL of the first cluster

12. A procurement agent hosted on Amazon Bedrock AgentCore Runtime runs every night with no user signed in. Through an AgentCore Gateway target it calls a supplier-catalogue API that a partner hosts. The API accepts only OAuth 2.0 access tokens that the partner's authorization server issues to registered clients. Security requires that the client secret never appears in agent code, environment variables or prompts, and that tokens are obtained and renewed without custom code. Which solution meets these requirements?
   A. An AgentCore Identity OAuth 2.0 credential provider that uses the authorization code grant with user consent
   B. A Lambda tool that reads the client secret from a KMS-encrypted environment variable and requests the tokens
   C. An IAM execution role for the agent runtime whose credentials sign each request with Signature Version 4
   D. An AgentCore Identity OAuth 2.0 credential provider that uses the client credentials grant for the target

13. A payments company is designing a new card-tokenisation service. Architecture and data flow diagrams exist, but no code has been written. The CISO wants a systematic way to find what can go wrong in this design, to decide which mitigations to fund first, and to keep the result current whenever the design changes. Which approach meets these requirements?
   A. Review the design with the security pillar of the AWS Well-Architected Tool and record improvements
   B. Run threat-modelling workshops on the design with STRIDE and keep a living register of the mitigations
   C. Map the design to PCI DSS controls in AWS Audit Manager and assign each control to an evidence owner
   D. Write the design as CloudFormation templates and check them with CloudFormation Guard in a pipeline

14. A company uses AWS Control Tower with eu-central-1 as its home Region and governs eu-central-1, eu-west-1, us-east-1 and ap-southeast-1. The accounts of a new regulated subsidiary sit in an OU named EU-Regulated and must be prevented from creating resources outside eu-central-1 and eu-west-1, while global services such as IAM stay usable. The other OUs must keep using all four Regions. The control must be preventive, and the cloud team wants AWS to maintain the policy content. Which solution meets these requirements?
   A. Enable the OU-level Region deny control, CT.MULTISERVICE.PV.1, on the EU-Regulated OU for the two EU Regions
   B. Enable the landing zone Region deny setting in AWS Control Tower with only the two EU Regions governed
   C. Deploy AWS Config rules to the EU-Regulated OU that flag resources created outside the two EU Regions
   D. Attach a permissions boundary with an aws:RequestedRegion condition to every IAM role in the EU-Regulated OU

15. A healthcare software company has 60 accounts in AWS Organizations with all features enabled and is about to process protected health information. Its lawyers require a Business Associate Addendum with AWS that covers every current and future account. Each quarter, its customers' auditors also ask for AWS's own SOC 2 and ISO 27001 reports for the underlying infrastructure. The two-person compliance team wants the least effort. Which combination of actions meets these requirements? (Select TWO)
   A. Accept the BAA under Account agreements in AWS Artifact in each one of the 60 member accounts
   B. Accept the BAA under Organization agreements in AWS Artifact from the management account
   C. Create AWS Audit Manager assessments that generate the AWS SOC 2 and ISO 27001 reports
   D. Open an AWS Support case every quarter to request the current SOC 2 and ISO 27001 reports
   E. Download the current AWS SOC 2 and ISO 27001 reports from AWS Artifact when auditors ask

16. A bank retrains its credit-scoring model every week with an Amazon SageMaker AI pipeline. The regulator requires that a named risk officer reviews the evaluation report and approves each model version before it serves production traffic, that a rejected version is never deployed, and that the record shows who approved each version. Which solution meets these requirements?
   A. Add a condition step to the pipeline that sets the model version to Approved when its AUC is above the agreed threshold
   B. Deploy every model version to production with a canary traffic shift and roll back when CloudWatch alarms fire
   C. Register each version as PendingManualApproval and deploy from an EventBridge rule once its status is Approved
   D. Deploy every model version as a shadow variant and promote it automatically after seven days without errors

## Cost-optimized design

17. A consulting firm runs an internal research agent on Amazon Bedrock. Overnight the agent works through multi-step tool-calling loops to prepare client briefings, and nobody reads a briefing before 8 a.m., so slower responses are acceptable. The volume varies tenfold from night to night, and finance refuses any term commitment. The model that the agent uses supports every Bedrock service tier. Which option lowers the inference cost the MOST without a redesign of the agent?
   A. Batch inference jobs that read the prompts from Amazon S3
   B. On-demand requests that specify the Flex service tier
   C. On-demand requests that specify the Priority service tier
   D. Reserved tier capacity that is sized for the busiest night

18. A marketing platform in us-east-1 generates advertising copy with a foundation model on Amazon Bedrock, and its on-demand requests are throttled during campaign launches. The prompts contain no personal data, and the legal team has confirmed that there is no restriction on where inference is processed. The company wants more throughput at the lowest token price, with no capacity commitment, and wants its CloudWatch and CloudTrail records to stay in us-east-1. Which solution meets these requirements?
   A. Purchase Provisioned Throughput with a one-month commitment sized for launch peaks
   B. Call the model through a United States geographic cross-Region inference profile
   C. Deploy the application in three Regions and route requests with Route 53 latency records
   D. Call the model through a global cross-Region inference profile from us-east-1

19. A company ingests 6 TB of application logs each month into Amazon CloudWatch Logs in the Standard log class. Of this, 5.5 TB is debug output that engineers query only with Logs Insights during incidents, and 0.5 TB is error logs that feed metric filters, alarms and a subscription filter to the SIEM. Every log group is set to never expire. Finance wants ingestion and storage costs reduced. Engineers must still query all logs with Logs Insights, and the alarms and the SIEM feed must keep working. Which solution meets these requirements?
   A. Write debug logs to new Infrequent Access log groups and keep error logs in Standard, with 30-day retention
   B. Recreate every log group in the Infrequent Access log class and set a 30-day retention period on each of them
   C. Keep every log group in the Standard log class and reduce the retention period from never expire to 30 days
   D. Deliver debug logs through Amazon Data Firehose to Amazon S3 and query them there with Amazon Athena

20. A cost report shows about 8,760 USD a month in public IPv4 address charges for 2,400 EC2 instances that sit in public subnets with auto-assigned public IPv4 addresses. Public IP Insights and flow logs show that the instances receive user traffic only through Application Load Balancers and that their only outbound calls go to Amazon S3 and Amazon DynamoDB in the same Region. The company owns no IPv4 address space. Which change removes most of this charge with the LEAST ongoing cost?
   A. Replace the auto-assigned public IPv4 addresses with Elastic IP addresses that are allocated from the Amazon pool
   B. Add IPv6 CIDR blocks to the public subnets and assign an IPv6 address to every instance next to its IPv4 address
   C. Move the instances to private subnets without public IPv4 addresses and add gateway endpoints for S3 and DynamoDB
   D. Move the instances to private subnets without public IPv4 addresses and add a NAT gateway in each Availability Zone

## Resilience, migration & business continuity

21. A ticketing company runs a stateless API on Amazon EKS in eu-west-1 and keeps its data in DynamoDB global tables. The board requires the API to survive the loss of a Region with an RTO of 5 minutes, with no manual deployment step during a failover and with the same application version in both Regions at all times. A second EKS cluster already exists in eu-central-1. Which combination of actions meets these requirements with the LEAST operational overhead? (Select TWO)
   A. Use the EKS Capability for Argo CD to sync both clusters continuously from the same Git repository
   B. Back up the eu-west-1 cluster with AWS Backup, copy to eu-central-1, and restore there on failover
   C. Add a pipeline stage that applies the manifests to the eu-central-1 cluster when a failover is declared
   D. Create an AWS Global Accelerator with one endpoint group per Region that contains that Region's ALB
   E. Enable Amazon Application Recovery Controller zonal shift for the ALB that serves eu-west-1

22. An online bank runs its customer API as an Amazon ECS service on AWS Fargate behind an ALB in ap-southeast-1, with an Aurora global database that has a secondary cluster in ap-southeast-2. The regulator requires an RTO of 10 minutes for a Regional outage. In the last test, creating the ECS cluster and service in ap-southeast-2 from CloudFormation took 35 minutes, and tasks then failed to start because their images are stored only in the ap-southeast-1 Amazon ECR registry. The standby must not run at full size. Which solution meets these requirements?
   A. Replicate ECR images to ap-southeast-2 and keep creating the cluster and service from CloudFormation at failover
   B. Replicate ECR images to ap-southeast-2 and run the service there at a reduced task count with Route 53 failover records
   C. Run the service in ap-southeast-2 at full task count with task definitions that reference the ap-southeast-1 registry
   D. Spread the tasks across three Availability Zones in ap-southeast-1 and turn on Availability Zone rebalancing

23. A manufacturer must leave a leased data centre in nine months. It will rehost 700 VMware virtual machines, Windows and Linux, on Amazon EC2 in six accounts with no code changes. The migration team of four has no time for manual dependency mapping, wave planning, conversion of the VMware network configuration, or replication setup for every wave. Cutover downtime must stay under one hour per application. Which solution meets these requirements with the LEAST manual effort?
   A. AWS Transform for VMware, with its agents driving each stage and AWS Transform MGN as the replication engine
   B. AWS Transform MGN used from its own console, with replication and launch settings configured by the team
   C. Amazon Elastic VMware Service, with the virtual machines moved by VMware HCX into a VCF environment in a VPC
   D. AWS Elastic Disaster Recovery replication to each account, with a planned failover to AWS used as the cutover

24. A company with 90 accounts protects EBS volumes, RDS databases and EFS file systems with AWS Backup. Backups are encrypted with customer managed KMS keys that live in each workload account. In a ransomware exercise, an attacker with administrator rights in a workload account deleted recovery points and scheduled the KMS keys for deletion. The company now requires backup copies that nobody can delete during the retention period, that stay readable if the workload account's keys are destroyed, and that can be restored directly in a clean recovery account without copying them first. Which solution meets these requirements?
   A. Apply AWS Backup Vault Lock in governance mode to the existing backup vault in each workload account
   B. Apply AWS Backup Vault Lock in compliance mode to the existing backup vault in each workload account
   C. Lock every EBS snapshot in compliance mode with Amazon EBS snapshot lock for the retention period
   D. Copy backups to a logically air-gapped vault and share it with the recovery account through AWS RAM

## Operational excellence & automation

25. A legal-technology company runs its own RAG pipeline, with retrieval from an Amazon OpenSearch Service domain and a model hosted on Amazon SageMaker AI. Before each monthly release it wants to score 500 test questions for retrieval relevance, answer correctness and faithfulness to the retrieved passages, and to stop the release when scores fall. There is no budget for human reviewers and no time to move the pipeline to another service. Which solution meets these requirements with the LEAST custom tooling?
   A. An Amazon Bedrock model evaluation job that sends the answers to a human work team for rating
   B. An Amazon Bedrock guardrail with contextual grounding checks applied to production responses
   C. An Amazon Bedrock RAG evaluation job with an evaluator model and the pipeline's own responses
   D. An Amazon Bedrock knowledge base built from the same documents and scored with its own evaluation

26. A lender has used Amazon SageMaker Model Monitor for two years, with data capture on a real-time endpoint and a data quality schedule that compares inputs with the training baseline. Over three months the model's default predictions have become less accurate because customer behaviour changed, yet the data quality reports show no violations. The real repayment outcome is known 30 days after each prediction. The team wants an alarm when precision falls below the baseline. Which solution meets these requirements?
   A. Add a model quality monitoring schedule and upload the repayment outcomes as ground truth labels
   B. Tighten the constraint thresholds that the existing data quality monitoring schedule evaluates each hour
   C. Create CloudWatch alarms on the ModelLatency and Invocation5XXErrors metrics of the endpoint
   D. Add a feature attribution drift schedule with SageMaker Clarify against the training baseline

27. After a front-end release of an e-commerce single-page application, conversion fell in Brazil and Mexico, and support tickets mention a blank checkout page on older Android phones. API latency and error metrics are healthy. CloudWatch Synthetics canaries that run the checkout script every five minutes from us-east-1 and sa-east-1 all pass. The team must find which pages, browsers and devices are affected and must see the JavaScript errors that real customers hit. Which solution meets these requirements?
   A. Run the existing Synthetics canaries every minute and add four more Regions to their schedule
   B. Enable AWS X-Ray active tracing on the API Gateway stages and the Lambda functions behind them
   C. Create a CloudWatch Internet Monitor for the CloudFront distribution that serves the application
   D. Create a CloudWatch RUM app monitor and add its web client snippet to the application's pages

28. A platform team runs a 250-node Amazon EKS cluster on EC2 with standard Container Insights. During incidents it sees cluster, node and service averages, but it cannot tell which container in which pod is being throttled, and it has no view of API server latency. The team wants ready-made CloudWatch dashboards that drill down from cluster to container and include control plane metrics, and it does not want to run or build its own metrics stack. Which solution meets these requirements with the LEAST operational overhead?
   A. Enable CloudWatch Application Signals for the workloads and use its service dashboards and service level objectives
   B. Install the Amazon CloudWatch Observability EKS add-on for Container Insights with enhanced observability
   C. Enable every EKS control plane log type and analyse the log groups with CloudWatch Logs Insights queries
   D. Create an Amazon Managed Service for Prometheus scraper for the cluster and build Amazon Managed Grafana dashboards

29. An operations team uses an AWS Systems Manager Automation runbook that patches and reboots EC2 instances, targeted by tag across 1,800 instances in 25 accounts. Last month a faulty kernel patch reached every instance at once and caused an outage. A new policy says that automated remediation must change only a small part of the fleet at a time and must stop by itself when failures begin, with nobody watching the run. Which solution meets this policy?
   A. Split the fleet into 20 tag groups and start one execution per group each hour with EventBridge Scheduler
   B. Add a rollback step that the patch step calls with onFailure, so that a failed instance restores itself
   C. Run the automation with rate controls: a concurrency of 5 percent and an error threshold of 2 percent
   D. Set a seven-day auto-approval delay for kernel patches in the patch baseline that the runbook uses

30. A bank deploys 300 Lambda functions from a pipeline in a tooling account. In a recent incident, a developer who had update permissions uploaded a .zip file built on a laptop straight to a production function. Production functions must now accept only code packages that the pipeline's build stage produced, and any other package must be rejected when someone tries to deploy it. Which combination of actions meets these requirements? (Select TWO)
   A. Encrypt the build artifacts in the pipeline's S3 bucket with a customer managed KMS key
   B. Attach a code signing configuration to the functions with the untrusted artifact policy set to Warn
   C. Add an AWS Signer signing job after the build stage that uses a signing profile only the pipeline can use
   D. Enable S3 Object Lock in compliance mode on the bucket that stores the pipeline's build artifacts
   E. Attach a code signing configuration that allows only that signing profile, with the policy set to Enforce

## Answers

| # | Answer | Why |
| --- | --- | --- |
| 1 | B,D | Options B and D are correct: with DNS64 the Route 53 Resolver synthesises an address in 64:ff9b::/96 for the IPv4-only partner API and the NAT gateway performs NAT64, while an egress-only internet gateway is stateful and allows only outbound IPv6, so the internet cannot initiate connections. A leaves an inbound path through the internet gateway and depends on security groups; C puts IPv4 back into subnets that were made IPv6-only because IPv4 space ran out; E only forwards DNS queries and translates no packets. |
| 2 | C | Option C is correct: the dualstack address type gives the ALB both A and AAAA records, the ALB keeps talking to targets by the IP address type of the target group so the IPv4 targets stay unchanged, and inbound IPv6 needs a ::/0 route to the internet gateway. A removes public IPv4, so existing IPv4 clients can no longer connect; B blocks inbound IPv6 because an egress-only internet gateway allows outbound connections only; D changes the targets and bypasses the load balancer. |
| 3 | B | Option B is correct: EKS Anywhere is customer-managed Kubernetes software that runs on your own infrastructure, is the EKS option for isolated or air-gapped environments, and is covered by AWS support with an Enterprise Subscription. A needs a network path to the control plane in a Region; C needs the Outposts service link to its parent Region; D is the same Kubernetes distribution, but on its own it has community support only. |
| 4 | D | Option D is correct: with EKS Hybrid Nodes AWS hosts and manages the control plane in the Region while the company's own machines join as nodes, and EKS add-ons, access entries and Pod Identity are supported. A leaves the control plane hosted and upgraded by the team; B runs the nodes on AWS hardware, so the existing servers are not used; C only shows the clusters in the console, and the team still runs every control plane. |
| 5 | A | Option A is correct: in tenant isolation mode Lambda routes each invocation by tenant ID to execution environments that are never reused across tenants, with one function for all tenants; the mode can only be enabled when a function is created. B isolates, because each version has its own environments, but it means publishing and routing to 6,000 per-tenant versions and aliases; C limits access to AWS data but the environment and /tmp are still shared; D only shortens cold starts, and a restored environment is reused for later invocations from any tenant. |
| 6 | C | Option C is correct: an AppSync Event API is a serverless WebSocket pub/sub service where clients subscribe to channels and the service broadcasts each published event to all subscribers, with Cognito supported as an authorization type and publishing over HTTP. A requires storing connection IDs and writing fan-out code that calls the connections API once per client; B means operating containers and a cache; D is polling, not push. |
| 7 | B | Option B is correct: asynchronous inference queues requests, supports payloads up to 1 GB and processing up to one hour, can notify through SNS and can scale to zero instances when idle. A is limited to 25 MB payloads and 60 seconds for regular responses; C is limited to 4 MB and 60 seconds and has no GPU support; D processes the scans only at night, which misses the one-hour target. |
| 8 | D | Option D is correct: a Lambda durable function is written in a standard language (such as Python, TypeScript or Java), checkpoints each step, can suspend for up to one year and incurs no compute charge while it waits. A works but the workflow is defined in Amazon States Language outside the Python code, which the team ruled out; B cannot run for five days because Express workflows are limited to five minutes; C still leaves the team owning the state tracking that causes the incidents. |
| 9 | A | Option A is correct: IAM Roles Anywhere exchanges an X.509 certificate from a registered trust anchor (the company CA) for temporary role credentials through the credential helper, so the existing PKI is reused and no long-lived keys remain. B also works, but it adds a second CA and a reissue of 350 certificates when the existing CA can be the trust anchor; C requires building and running a new identity provider; D still needs the IAM user access keys on each server to call GetSessionToken. |
| 10 | A,C | Options A and C are correct: IAM Roles Anywhere checks certificates against a CRL that you import, so only the stolen certificate is refused, and trust policy conditions on the certificate attributes that are mapped to session tags (such as x509Subject/CN) limit which certificates can assume each role. B stops all 120 servers; D has no effect because IAM Roles Anywhere does not call OCSP responders or CRL distribution points; E shortens sessions but the stolen certificate can still request new ones. |
| 11 | C | Option C is correct: EKS Pod Identity needs no OIDC provider, the role trusts the pods.eks.amazonaws.com service principal once, and the same role can be associated in any cluster with no trust policy change; it is supported on Linux EC2 nodes. A fails because a federated principal cannot be a wildcard and every cluster still needs its own OIDC provider; B avoids the size limit but makes 25 new roles at every upgrade instead of roles that work on any cluster; D is not possible, because EKS gives each cluster its own issuer URL. |
| 12 | D | Option D is correct: an AgentCore Identity OAuth 2.0 credential provider keeps the client ID and secret in the token vault and uses the client credentials (two-legged) grant, so the gateway obtains, caches and renews tokens with no user and no agent code. A needs a user to give consent and no user is signed in; B puts the secret in an environment variable and adds custom token code; C fails because the partner API accepts OAuth tokens, not SigV4 signatures. |
| 13 | B | Option B is correct: threat modelling is the systematic way to enumerate threats (for example with STRIDE on a data flow diagram) and prioritise mitigations; AWS guidance is to start it as early as possible in the design and to treat the model as a living document that is revisited on major changes. A checks the design against general best practices and does not enumerate the threats to this design's data flows; C collects compliance evidence from resources that already run; D finds misconfigured resources in templates, not design-level threats such as abuse of a trust boundary. |
| 14 | A | Option A is correct: CT.MULTISERVICE.PV.1 is the configurable Region deny control that is applied to a chosen OU, is implemented as an AWS-managed SCP, exempts global services and must include the home Region, which here is eu-central-1. B applies to the whole landing zone, so the other OUs would lose us-east-1 and ap-southeast-1; C is detective, not preventive; D must be attached to every role by the team and is not maintained by AWS. |
| 15 | B,E | Options B and E are correct: an organization agreement accepted in AWS Artifact by the management account covers all existing and future member accounts, and AWS's compliance reports such as SOC and ISO are downloaded on demand from AWS Artifact. A must be repeated in each account and misses future accounts; C collects evidence about the company's own use of AWS and does not produce AWS's auditor reports; D adds a manual request every quarter when the reports are self-service. |
| 16 | C | Option C is correct: a model version registered in SageMaker Model Registry as PendingManualApproval is not deployed until a person changes its status to Approved, that change can start the deployment through EventBridge, and the update call is recorded with the identity of the approver. A approves automatically on a metric with no person involved; B and D put the model in front of production systems with no human approval. |
| 17 | B | Option B is correct: the Flex service tier gives lower-cost access for non-time-sensitive workloads, is chosen per request with no commitment and needs no change to the agent's tool-calling loop. A fails because a batch job is asynchronous and returns each record's single response in S3 when the job ends, so a loop that feeds each tool result into the next call would need a redesign; C is a price premium for faster responses; D requires a term commitment and sits idle on quiet nights. |
| 18 | D | Option D is correct: a global cross-Region inference profile routes requests across commercial Regions for more throughput, has no extra routing charge, costs about 10 percent less per token than a geographic profile and keeps CloudWatch and CloudTrail records in the source Region. B also adds throughput but at the higher geographic price, which is only needed for residency constraints; A needs a commitment and is idle between launches; C adds operations work, spreads logs over three Regions and does not lower the token price. |
| 19 | A | Option A is correct: the Infrequent Access log class (renamed Essentials in 2026, same features) has a lower ingestion price and still supports Logs Insights, which suits the debug logs, while the error logs stay in Standard because Infrequent Access does not support metric filters or subscription filters; a retention period cuts storage. B breaks the alarms and the SIEM feed; C lowers storage only and leaves the ingestion charge unchanged; D moves debug logs out of Logs Insights. |
| 20 | C | Option C is correct: every public IPv4 address costs 0.005 USD per hour whether or not it is in use, the instances need none because users arrive through the load balancers, and gateway endpoints for S3 and DynamoDB have no charge. A costs the same per address; B leaves the public IPv4 addresses attached and charged; D removes the addresses but adds NAT gateway hourly and data processing charges. |
| 21 | A,D | Options A and D are correct: the managed Argo CD capability keeps both clusters in sync with one Git repository without the team running Argo CD, and Global Accelerator health-checks the endpoint in each Region and moves traffic to the healthy Region automatically. B is backup and restore, which cannot meet a 5-minute RTO; C is a deployment step during failover and lets versions drift; E moves traffic away from one Availability Zone, not away from a Region. |
| 22 | B | Option B is correct: ECR cross-Region replication places the images in ap-southeast-2, a scaled-down service there is already running behind its own load balancer (warm standby) and Route 53 failover records move traffic when health checks fail. A fixes the images but keeps the 35-minute build; C runs at full size and still depends on the registry in the failed Region; D protects against the loss of an Availability Zone only. |
| 23 | A | Option A is correct: AWS Transform for VMware uses agents for discovery, dependency mapping, wave planning and network translation, and rehosts servers with the AWS Transform MGN replication engine (the renamed AWS Application Migration Service), which gives short cutovers. B uses the same replication but the team plans and configures every wave by hand; C keeps the machines on VMware in AWS, not on Amazon EC2, and the planning stays manual; D is a disaster recovery service with no discovery, wave planning or network conversion. |
| 24 | D | Option D is correct: a logically air-gapped vault is locked in compliance mode by default, can encrypt with an AWS owned key so the workload account's keys are not needed, and can be shared through AWS RAM so the recovery account restores directly from it. A can be removed by a user with the right IAM permissions; B blocks deletion but the copies still depend on keys in the compromised account and are not shared for direct restore; C covers EBS snapshots only, not RDS or EFS. |
| 25 | C | Option C is correct: Amazon Bedrock RAG evaluation jobs use an evaluator model as judge for retrieval and generation metrics and accept bring-your-own-inference responses, so a RAG system hosted anywhere can be scored from a prompt dataset in S3. A needs human raters, for which there is no budget; B filters live responses at run time and does not score a test set before release; D means rebuilding the pipeline on another service. |
| 26 | A | Option A is correct: model quality monitoring merges ground truth labels that you upload with the captured predictions, computes metrics such as precision against a baseline and publishes them to CloudWatch for alarms. B cannot help because the inputs have not drifted, only the relationship between inputs and outcomes; C measures endpoint health, not accuracy; D tracks changes in feature importance and does not compare predictions with real outcomes. Note that Model Monitor is closed to new customers, so this applies to existing users. |
| 27 | D | Option D is correct: CloudWatch RUM collects page load performance, JavaScript errors and HTTP errors from real user sessions and breaks them down by page, browser, device and location. A only repeats a scripted path from AWS-run browsers, which already passes; B traces the server side, which is healthy; C measures internet path health between users and AWS, not errors inside the browser. |
| 28 | B | Option B is correct: the CloudWatch Observability EKS add-on turns on Container Insights with enhanced observability, which adds pod and container level metrics, control plane metrics from the API server and etcd, and curated drill-down dashboards. A shows request metrics for each service, not container throttling or the control plane; C gives control plane logs, not per-container metrics; D removes the collectors to run, but the team must still build the dashboards and they are not in CloudWatch. |
| 29 | C | Option C is correct: Automation rate controls limit how many targets run at once (concurrency) and stop sending the automation to more targets when the error threshold is reached, which works like a circuit breaker for the rollout. A limits each batch, but nothing stops the later batches when failures begin; B restores only the instance that failed, and the other instances are still patched; D delays the patch but it still reaches the whole fleet at once. |
| 30 | C,E | Options C and E are correct: AWS Signer signs the package in the pipeline with a signing profile, and a Lambda code signing configuration that lists only that profile with the Enforce policy makes Lambda reject unsigned or wrongly signed packages at deployment. A protects confidentiality, not origin; B logs a warning but still allows the deployment; D makes artifacts immutable in S3 but does not stop a direct upload to a function. |
