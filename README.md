# 🚀 Highly Available Web Application using AWS ALB & Auto Scaling

## 📖 Project Overview

This project demonstrates the deployment of a **Highly Available Web Application** on AWS using **Application Load Balancer (ALB)** and **Auto Scaling Group (ASG)**. The entire infrastructure is provisioned using **AWS CloudFormation (YAML)**, enabling Infrastructure as Code (IaC) for automated and repeatable deployments.

---

# 🏗️ Architecture Diagram

```text
                     Internet
                         │
                         ▼
           Application Load Balancer (ALB)
                         │
          ┌──────────────┴──────────────┐
          │                             │
          ▼                             ▼
   EC2 Instance 1                 EC2 Instance 2
  (Apache Installed)             (Apache Installed)
          │                             │
          └──────────────┬──────────────┘
                         │
                         ▼
                    Target Group
                         │
                         ▼
                Auto Scaling Group
                         │
                         ▼
                 Launch Template
```

---

# ☁️ CloudFormation

```text
cloudformation/
└── template.yaml
```

The CloudFormation template automatically creates:

- Amazon VPC
- Internet Gateway
- Route Table
- Two Public Subnets
- Security Group
- Launch Template
- Amazon EC2 Instances
- Application Load Balancer (ALB)
- Target Group
- Auto Scaling Group

---

# 🛠️ AWS Services Used

- Amazon VPC
- Public Subnets
- Internet Gateway
- Route Tables
- Security Groups
- Amazon EC2
- Apache HTTP Server
- Launch Template
- Application Load Balancer (ALB)
- Target Group
- Auto Scaling Group (ASG)
- AWS CloudFormation

---

# ✨ Features

- Highly Available Architecture
- Fault Tolerant Infrastructure
- Automatic Load Balancing
- Auto Scaling
- Health Checks
- Infrastructure as Code (IaC)
- Automated Apache Installation using User Data

---

# 📋 Deployment Workflow

1. Deploy the CloudFormation template.
2. Create a VPC.
3. Create two Public Subnets in different Availability Zones.
4. Attach an Internet Gateway.
5. Configure the Route Table.
6. Create a Security Group.
7. Create a Launch Template.
8. Install Apache Web Server using User Data.
9. Create a Target Group.
10. Create an Application Load Balancer.
11. Create an Auto Scaling Group.
12. Launch two EC2 instances.
13. Verify the application using the ALB DNS.
14. Test Auto Scaling by terminating one EC2 instance.
15. Verify automatic instance replacement.

---

# 📂 Repository Structure

```text
aws-highly-available-web-app-alb-autoscaling/
│
├── README.md
├── cloudformation/
│   └── template.yaml
│
├── architecture/
│   └── architecture-diagram.png
│
├── screenshots/
│   ├── 01-cloudformation-stack.png
│   ├── 02-vpc-resource-map.png
│   ├── 03-security-group.png
│   ├── 04-launch-template.png
│   ├── 05-target-group.png
│   ├── 06-load-balancer.png
│   ├── 07-auto-scaling-group.png
│   ├── 08-ec2-instances.png
│   ├── 09-health-check.png
│   ├── 10-web-application.png
│   ├── 11-instance-termination.png
│   ├── 12-instance-replacement.png
│   └── 13-final-demo.png
│
└── LICENSE
```

---

---

## 📸 Screenshots

### 1. CloudFormation Stack
Shows the successful deployment of the CloudFormation stack.

![CloudFormation Stack](screenshots/01-cloudformation-stack.png)

---

### 2. VPC Resource Map
Displays the VPC architecture including public subnets, route table, and Internet Gateway.

![VPC Resource Map](screenshots/02-vpc-resource-map.png)

---

### 3. Security Group
Shows the inbound and outbound rules configured for the web application.

![Security Group](screenshots/03-security-group.png)

---

### 4. Launch Template
Displays the EC2 Launch Template configuration used by the Auto Scaling Group.

![Launch Template](screenshots/04-launch-template.png)

---

### 5. Target Group
Shows the Target Group configuration and registered EC2 instances.

![Target Group](screenshots/05-target-group.png)

---

### 6. Application Load Balancer
Displays the Application Load Balancer configuration and DNS endpoint.

![Application Load Balancer](screenshots/06-load-balancer.png)

---

### 7. Auto Scaling Group
Shows the Auto Scaling Group configuration with desired, minimum, and maximum capacity.

![Auto Scaling Group](screenshots/07-auto-scaling-group.png)

---

### 8. EC2 Instances
Displays the EC2 instances launched automatically by the Auto Scaling Group.

![EC2 Instances](screenshots/08-ec2-instances.png)

---

### 9. Target Group Health Check
Shows that all EC2 instances are healthy and successfully passing health checks.

![Health Check](screenshots/09-health-check.png)

---

### 10. Web Application
Displays the web application accessed through the Application Load Balancer DNS.

![Web Application](screenshots/10-web-application.png)

---

### 11. EC2 Instance Termination
Demonstrates manually terminating one EC2 instance to test Auto Scaling.

![Instance Termination](screenshots/11-instance-termination.png)

---

### 12. Auto Scaling Instance Replacement
Shows the Auto Scaling Group automatically launching a replacement EC2 instance.

![Instance Replacement](screenshots/12-instance-replacement.png)

---

### 13. Final Project Demo
Final verification showing the highly available web application running successfully after automatic recovery.

![Final Demo](screenshots/13-final-demo.png)


---

# 🧪 Auto Scaling Test

### Step 1
Access the application using the ALB DNS name.

### Step 2
Terminate one running EC2 instance.

### Step 3
Observe the Auto Scaling Group automatically launching a new EC2 instance.

### Step 4
Verify that the new instance becomes **Healthy** in the Target Group.

### Step 5
Refresh the ALB DNS URL and confirm the application remains accessible without downtime.

---

# 💡 Learning Outcomes

- AWS CloudFormation
- Infrastructure as Code (IaC)
- Amazon VPC
- EC2
- Launch Templates
- Application Load Balancer
- Target Groups
- Auto Scaling Groups
- Health Checks
- High Availability
- Fault Tolerance
- AWS Networking
- Linux Administration

---

# 👨‍💻 Author

**Harish Raj S**

🎓 B.Tech – Computer Science and Business Systems

☁️ Aspiring Cloud & DevOps Engineer

---

## ⭐ If you found this project helpful, consider giving it a Star!