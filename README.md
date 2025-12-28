# 🚀 AWS 2-Tier Architecture Project (EC2 + RDS)

A hands-on AWS project demonstrating a **secure and production-style 2-tier architecture**, where an application running on Amazon EC2 communicates with a private Amazon RDS MySQL database using VPC networking and Security Groups.

---

## 📌 Project Overview

This project was built to understand and implement **real-world cloud architecture concepts**, including:
- Network isolation using public and private subnets
- Secure communication between application and database layers
- Monitoring and validation using AWS tools

---

## 🏗️ Architecture Summary

**2-Tier Architecture Design:**
- **Application Tier**: Amazon EC2 in a public subnet
- **Database Tier**: Amazon RDS (MySQL) in private subnets (Multi-AZ)
- **Internet Gateway**: Allows public access only to EC2
- **Security Groups**: Enforce least-privilege access

> 🔐 The database has **no public access** and is reachable only from the EC2 instance.

---

## 🖥️ Step 1: Application Tier (EC2)

An Amazon EC2 instance was launched in a public subnet to host a sample web application.

**Proof: Application running in browser**

![Application Running](screenshots/app-running-browser.png)

---

## 🔐 Step 2: Secure Access to EC2 (SSH)

Secure access to the EC2 instance was established using SSH key-based authentication via Git Bash.

![SSH Access](screenshots/git-ssh-mysql.png)

---

## 🗄️ Step 3: Database Tier (Amazon RDS – MySQL)

An Amazon RDS MySQL database was deployed in private subnets across multiple Availability Zones.

**Proof: EC2 → RDS connectivity**

![EC2 to RDS Connection](screenshots/ec2-rds-connection.png.png)

---

## 🌐 Step 4: Networking Configuration

The architecture uses a custom VPC with proper subnet segmentation and routing.

### Subnets
![Subnets](screenshots/subnets.png)

### Route Tables
![Route Tables](screenshots/route-tables.png)

---

## 🛡️ Step 5: Security Groups

Security Groups were configured following least-privilege principles:
- EC2 allows SSH (22) and HTTP (80)
- RDS allows MySQL (3306) **only from EC2 Security Group**

![Security Groups](screenshots/security-groups.png)

---

## 📊 Step 6: Monitoring & Validation

Amazon CloudWatch was used to monitor EC2 instance performance and CPU utilization.

![CPU Utilization](screenshots/cpu-utilization.png)

---

## ⚙️ AWS Services Used

- Amazon EC2
- Amazon RDS (MySQL)
- Amazon VPC
- Security Groups
- Internet Gateway
- Route Tables
- Amazon CloudWatch

---

## 💻 Commands Reference

All important commands used during the project are documented here:

📄 `commands/ec2-rds-commands.txt`

Example:
```bash
ssh -i TwoTier-Key.pem ec2-user@<EC2-PUBLIC-IP>
mysql -h <RDS-ENDPOINT> -u admin -p
