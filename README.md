production-level AWS CloudFormation YAML template that creates



1 VPC
2 public subnets
1 private subnet
Internet Gateway
Public route table
Private route table
Windows Bastion Host in a public subnet
2 Windows Server EC2 instances in the private subnet
Internet-facing Application Load Balancer across 2 public subnets
ALB target group registering both Windows servers
Security groups for:
ALB
Windows Bastion Host
Private Windows application servers
VPC endpoints
IAM role and instance profile for SSM
VPC endpoints for private SSM access
IMDSv2 enforced
Encrypted GP3 EBS volumes
IIS installed on both Windows servers using UserData
