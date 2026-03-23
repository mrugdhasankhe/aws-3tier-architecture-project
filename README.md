# AWS 3-Tier Architecture Project

## Project Overview
This project demonstrates deployment of a highly available and scalable web application on AWS using a 3-tier architecture.

Architecture layers:
- Presentation Layer → Application Load Balancer
- Application Layer → EC2 Instances (Auto Scaling)
- Database Layer → Amazon RDS

## Architecture Diagram
![Architecture](three-tier-architecture.jpg)

---

## AWS Services Used
- VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- EC2 Instances
- Apache Web Server
- Application Load Balancer (ALB)
- Target Group
- Launch Template
- Auto Scaling Group
- Amazon RDS
- DB Subnet Group

---

## Network Configuration

- Created a custom VPC
- Created public subnets (for Load Balancer)
- Created private subnets (for EC2)
- Created database subnets (for RDS)
- Attached Internet Gateway to VPC
- Created NAT Gateway for private subnet internet access
- Configured route tables:
  - Public route → Internet Gateway
  - Private route → NAT Gateway

---

## Security Configuration

- ALB Security Group → Allows HTTP (port 80)
- EC2 Security Group → Allows traffic only from ALB
- RDS Security Group → Allows access only from EC2

---

## EC2 Setup (Initial Testing)

- Initially launched EC2 instances manually for testing
- Installed Apache Web Server:

```bash
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
echo "Hello from Instance 1" > /var/www/html/index.html
```

- Verified using:
```bash
curl localhost
```

- Later replaced manual EC2 setup with Launch Template and Auto Scaling

---

## Database Setup (RDS)

- Created DB Subnet Group using private db subnets
- Created RDS instance inside DB subnet group
- Configured security group to allow access only from EC2 instances

---

## Load Balancer Configuration

- Created Target Group
- Registered EC2 instances
- Created Application Load Balancer (ALB)
- Configured listener on port 80
- Verified target group health status

---

## Auto Scaling Configuration

- Created Launch Template
- Added user data script for Apache setup
- Created Auto Scaling Group
- Set desired capacity to 2 instances
- Attached Auto Scaling Group to Target Group
- Enabled multi-AZ deployment

---

## Testing and Validation

### Load Balancer Test
- Accessed application using ALB DNS
- Verified web application is reachable

### Auto Scaling Test
- Terminated one EC2 instance manually
- New instance was automatically created by Auto Scaling

### Instance Refresh Test
- Updated Launch Template user data
- Started Instance Refresh
- Old instances replaced with new updated instances

---

## Challenges / Issues Faced

- EC2 instance was not accessible initially
- Issue identified with NAT Gateway and routing
- Fixed by configuring proper route tables and NAT

- Target group showed unhealthy instances
- Fixed by correcting port and security group settings and reboot

---

## ScreenShots

### VPC
![VPC](ScreenShots/VPC.png)

### Subnets
![Subnets](ScreenShots/Subnets.png)

### EC2 Instances
![EC2](ScreenShots/EC2_instances.png)

### RDS
![RDS](ScreenShots/RDS.png)

### Load Balancer
![ALB](ScreenShots/ALB.png)

### Auto Scaling Group
![ASG](ScreenShots/Auto_Scaling_Group.png)

### Instance Refresh Result
![Refresh](ScreenShots/After_Refresh_Instances.png)

### Testing (Auto Scaling Behaviour)

#### Without Auto Scaling
![Without ASG](ScreenShots/System_Test1_WithoutAutoScaling.png)

#### With Auto Scaling (Multiple Instances Running)
![With ASG](ScreenShots/System_Test2_WithAutoScaling.png)

#### Instance Termination Test (Auto Scaling Replacement)
![Termination Test](ScreenShots/System_AutoScaling-Test-Instance_termination-test.png)

#### After Launch Template Update (Instance Refresh)
![After Refresh](ScreenShots/System_Test3_AfterTemplateModification.png)

## All Screenshots

All screenshots are available in the `ScreenShots` folder.
---

## Outcome

- Built a highly available AWS architecture
- Implemented secure networking using VPC
- Achieved fault tolerance using Auto Scaling
- Successfully integrated Load Balancer with EC2
- Gained hands-on experience with AWS services

---

## Author

Mrugdha Sankhe