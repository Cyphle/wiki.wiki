
ECS : Elastic Container Service
	- Launch docker container = launch ECS tasks on ECS clusters
	- Launch types
		○ EC2 Launch type
			§ EC2 are instances
			§ EC2 must run the ECS agent
			§ AWS start and stop containers
			§ Must provision EC2
		○ Fargate : serverless
			§ AWS runs ECS task based on CPU/RAM needed
			§ To scale, increase number of tasks
			§ Spot instances can be used
	- IAM roles
		○ EC2 launch type : ec2 instance profile
			§ Used by ecs agent
			§ Logs to cloudwatch logs
			§ Pull images from ecr
			§ Use ssm
		○ ECS task role
			§ Specific role per task
			§ Each role can be used for different services (ex : role to call s3 and role to call dynamodb)
	- Load balancer
		○ ELB can be set in front
		○ NLB for high throughput or pair with private like
	- Data volumes
		○ EFS
			§ Mount file systems on ECS tasks
	- Can create automatically ASG when setup cluster
	- A container is launch in an ECS task
		○ Create a task
		○ Launch a service from a task
		○ Also can launch task : like a batch job. Container that terminates after finishing
	- To setup an ELB for ECS tasks
		○ Need 2 security groups
			§ 1 for ELB
			§ 1 for ECS tasks : input from ELB
	- Can have Application Auto Scaling
		○ Criteria
			§ CPU utilization
			§ Memory
			§ ALB request
		○ Target tracking : based on target value for cloudwatch metric
		○ Step scaling : cloudwatch alarm
		○ Scheduling scaling : specified date/time
		○ ECS Auto scaling is not EC2 auto scaling
		○ For EC2
			§ ASG
			§ ECS Cluster capacity provider (better way)
	- Rolling updates is available
		○ Parametered with min and max % of healthy
	- Some scenarios
		○ Tasks invoked by event bridge : rule to run task on the go
		○ With event bridge schedule
		○ With SQS queue
	- Task definition
		○ In JSON to tell how to run container
		○ Informations
			§ Image name
			§ Port binding
				□ On EC2 launch type
					® If host port not set, it is set randomly
					® An ALB can use dynamic host port mapping to find ports
				□ On Fargate launch type
					® Each task has a unique private IP (there is no host)
					® Can only define host port
					® Set ENI ecs cluster to allow ALB
			§ Memory, cpu
			§ Env vars
				□ Hardcoded
				□ SSM
				□ Secrets manager
			§ Networking
			§ Iam role
				□ One IAM role per task definition to access another service
				□ Each task will have role definition
			§ Logging conf (ex : cloudwatch)
			§ Can define up to 10 containers
	- Data volumes (bind mounts)
		○ Share data between containers in the same task definition
		○ Works for EC2 and fargate tasks
		○ For EC2, use instance storage
		○ For Fargate, use ephemeral storage (20Gb to 200Gb)
	- Tasks placement
		○ For EC2 launch type
			§ ECS needs to choose placement depending on cpu, memory and port
		○ Does not work for fargate (no need)
		○ Task placement strategy
			§ Binpack : 
				□ based on least available CPU or memory
				□ Minimize instances (cost saving)
				□ Fill entirely instance
			§ Random
			§ Spread
				□ Place task evenly on specified valy (instance id, az, …)
			§ Can be mixed
		○ Task placement contraints
			§ distinctInstance : no task on same instance
			§ memberOf : place satisfying expression (can use cluster query language)

ECR : Elastic Container registry
	- Region service
	- Private and public gallery available
	- Backed by AWS S3
	- Set IAM role in instance in ecs cluster to pull images
	- Can perform vulnerability scaning
	- To use with cli, auth with aws cli and use docker command

EKS : Elastic Kubernetes Service
	- Supports EC2 launch mode
	- Supports Fargate
	- Expose EKS service with ELB
	- Node types
		○ Managed node groups 
			§ Parts of ASG
			§ Managed by AWS
			§ On demand and spot instances
		○ Self managed nodes
			§ Can use prebuilt eks optimized AMI
		○ Fargate
	- Data volumes
		○ Specify storageclass onn manisfest of EKS
		○ Use Container storage Interface (CSI)
		○ Support
			§ EBS
			§ EFS (Fargate uses this only)
			§ FSx for Lustre
			§ FSx for NetApp ONTAP

AWS Elastic Beanstalk
	- Principes
		○ Gives centric view of deploying an application
		○ Use all components of AWS
		○ Manages : capacity, load balancing, scaling, application health
		○ Service is free
	- Components
		○ Application : collection of components (environments, versions, confs)
		○ Application version
		○ Environment : collection of AWS resources
			§ Tiers : 
				□ web server environement tier : typically with ELB
				□ worker tier : typically no clients accessing, using sqs. Scale based on sqs messages
			§ Can create multiple environment
	- Flow
		○ Create application -> uplaod version -> launch environement -> manage environement
	- Supports : go, java, node, docker, … and can create own custom platform
	- Deployment modes
		○ Single instance (for dev env)
			§ 1 elastic IP, ec2 instance, rds master
		○ High availability with load balancer
			§ 1 rds on standby
		○ Options for updates
			§ All at once : fastest but instance are not available
				□ Fastest
				□ Has downtime
				□ No additional cost
			§ Rolling
				□ Application running below capacity
				□ Set bucket size for size of rotation
				□ No additional cost
				□ Both versions are running
				□ First stop bucket size of instances and then start new ones
			§ Rolling with additional batches : spins up new instances to move the batch
				□ Small additiona cost
				□ First add bucket size and remove old ones
				□ Good to keep capacity
			§ Immutable : deploy in a new asg and then swap all instances
				□ Zero downtime
				□ High additional cost
				□ Longest deployment
				□ Quick rollback
				□ Fun a first instance in new temporary asg to check if ok and then launch others
				□ Move new instances to old asg and kill temporary asg
			§ Blue green : create new environment and switch when ready
				□ Not an option but can be a strategy
				□ Very manual
				□ Use beanstalk swap url to change environment after done
			§ Traffic splitting : canary testing
				□ Use ELB to route percentage of traffic to new asg
	- CLI is available with many command to create, check, terminate, etc
	- App version are uploaded into zip (uploaded in S3)
	- Lifecycle policy
		○ Can store at most 1000 versions
		○ To clean old versions use lifecycle policy
			§ Based on time
			§ On space used
		○ Can choose to not delete bundled S3 to prevent data loss
	- Extensions
		○ All parameters can be configured in file
		○ File must be in .ebextensions folder in root of project
		○ File must end with .config
		○ All stuffs in extension files are deleted when application is deleted
	- Under the hood it uses cloud formation
		○ Possible to use cloud formation resources in .ebextensions
	- Cloning
		○ Can clone existing environment
	- How to perform a beanstalk migration
		○ Cannot change ELB type after creating an environment
		○ To migrate, clone without ELB
		○ Do not provision RDS with beanstalk for prod as it is linked to beanstalk lifecycle
	- With docker
		○ Provide
			§ Dockerfile
			§ Dockerrun.aws.json which describes image, port, volumes, logging, etc
		○ When single container, beanstalk does not use ECS
		○ When running multiple containers will create ecs cluster, ec2 instances, load balancer, task definition and execution
	- HTTPS
		○ From console
		○ From .ebextensions/securelistener-alb.config
		○ With ACM or cli
		○ Must have a security group
		○ Can have a redirec http -> https
	- Web server vs worker environment
		○ If tasks take time, can offload to worker environment
		○ Can define periodic tasks in cron.yaml
	- For custom platform
		○ Descibe AMI in Platform.yaml
		○ Use packer to create AMI
