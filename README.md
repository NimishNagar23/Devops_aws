# AWS Cloud Infrastructure Implementation ☁️

This repository contains detailed implementation guides and configuration scripts for deploying robust, scalable cloud architectures on Amazon Web Services (AWS).

## 🚀 Project Overview

The goal of this project is to demonstrate a manual, deep-dive understanding of AWS core services by building a **3-Tier Web Architecture** and implementing **Advanced S3 Data Patterns** from scratch using the AWS Management Console.

## 🏗️ Architecture 1: 3-Tier Web Application

A classic network architecture designed for security, scalability, and high availability.

### **Layers:**
1.  **Presentation Layer** 🌐:
    *   **Application Load Balancer (ALB)** in Public Subnets.
    *   Handles incoming internet traffic and offloads SSL.
2.  **Application Layer** 💻:
    *   **Amazon EC2** instances running Apache/PHP.
    *   Hosted in secure subnets, processing business logic.
3.  **Database Layer** 🗄️:
    *   **Amazon RDS (MySQL)** in Private Subnets.
    *   Isolated from the internet for maximum security.

### **Key Features Implemented:**
*   **VPC Networking**: Custom CIDR, Public/Private Subnet partition.
*   **Security Groups**: Least-privilege firewall rules for each tier.
*   **Health Checks**: ALB configuration to monitor instance health.

---

## 💾 Architecture 2: Advanced S3 Patterns

Implementation of secure, resilient, and event-driven storage solutions.

### **Capabilities:**
*   **Static Website Hosting**:
    *   hosting high-performance HTML/React endpoints directly on S3.
    *   Cost-effective serverless frontend delivery.
*   **Cross-Region Replication (CRR)**:
    *   Automated disaster recovery strategy.
    *   Syncing critical data from `us-east-1` (Source) to `eu-west-1` (DR Site).
*   **Event-Driven Notifications**:
    *   Integration with **Amazon SNS** to trigger email alerts on file uploads.

---

## 📂 Repository Structure

*   `3_tier_architecture_guide.md` - Step-by-step master guide for building the VPC, EC2, and RDS stack.
*   `S3_Advanced_Guide.md` - Documentation for Static Hosting, Replication, and SNS.
*   `index.html` - Sample frontend application for testing the S3 deployment.

## 🛠️ Technologies Used

*   **Compute**: Amazon EC2, Application Load Balancer
*   **Networking**: VPC, Subnets, Internet Gateway, Security Groups
*   **Storage**: Amazon S3 (Versioning, Policies, Website Hosting)
*   **Database**: Amazon RDS (MySQL)
*   **Messaging**: Amazon SNS
*   **Server**: Apache Web Server (httpd), PHP

## 📝 Usage

Clone this repository and follow the guides in the root directory to replicate this architecture in your own AWS Free Tier account.

```bash
# Connect to your web server (Example)
ssh -i your-key.pem ec2-user@your-ec2-ip
```

---
*Built by Nimish - AWS Cloud Enthusiast*



