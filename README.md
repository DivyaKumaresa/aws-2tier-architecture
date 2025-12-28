<<<<<<< HEAD
# AWS 2-Tier Architecture Project (EC2 + RDS)

## 📌 Project Overview
This project demonstrates a secure **2-tier architecture on AWS**, where:
- The **application tier** runs on an Amazon EC2 instance in a **public subnet**
- The **database tier** runs on Amazon RDS (MySQL) in **private subnets**
- Communication between tiers is controlled using **VPC networking and Security Groups**

This setup follows real-world cloud best practices for security and scalability.

---

## 🏗️ Architecture Overview
- Custom VPC with public and private subnets
- Internet Gateway attached to public subnet
- EC2 deployed in public subnet
- RDS MySQL deployed in private subnets across multiple Availability Zones
- Security Groups used to restrict access between tiers

---

## 🔐 Security Implementation
- EC2 Security Group allows:
  - SSH (22) for secure access
  - HTTP (80) for application access
- RDS Security Group allows:
  - MySQL (3306) access **only from EC2 Security Group**
- RDS has **no public access**, ensuring database isolation

---

## ⚙️ AWS Services Used
- Amazon EC2
- Amazon RDS (MySQL)
- Amazon VPC
- Internet Gateway
- Route Tables
- Security Groups
- Amazon CloudWatch

---

## 🧪 Proof of Implementation
The following screenshots prove that the architecture is correctly implemented:

- Application running in browser (served from EC2)
- Secure SSH access to EC2
- Successful EC2 → RDS database connection
- VPC subnets and route tables
- Security group rules
- CPU utilization metrics from CloudWatch

Screenshots are available in the `screenshots/` folder.

---

## 💻 Commands Used
Key commands used during implementation are documented here:

📄 `commands/ec2-rds-commands.txt`

Example:
```bash
ssh -i TwoTier-Key.pem ec2-user@<EC2-PUBLIC-IP>
mysql -h <RDS-ENDPOINT> -u admin -p
=======
# aws-2tier-architecture
AWS 2-TIER ARCHITECTURE USING EC2 AND RDS
>>>>>>> 241d74171d99754bcb401248f97bd28ed4deff9d
# aws-2tier-architecture
