# AWS Cloud Infrastructure & Storage Recovery

## Project Overview

This project demonstrates the practical implementation of AWS cloud infrastructure, networking, security, monitoring, and storage management.

The infrastructure was deployed using Amazon VPC, EC2, S3, EBS, and CloudWatch, with Linux administration tasks performed on an Ubuntu EC2 instance.

## Technologies Used

- AWS VPC
- Amazon EC2
- Amazon S3
- Amazon EBS
- AWS IAM
- Amazon CloudWatch
- Ubuntu Linux
- Apache Web Server

## Project Implementation

### 1. Networking
- Created a custom VPC with CIDR block `10.0.0.0/16`.
- Configured public and private subnets.
- Attached an Internet Gateway.
- Configured public and private route tables.

### 2. EC2 Deployment
- Launched an Ubuntu EC2 instance.
- Connected to the instance using SSH.
- Installed and configured Apache.
- Hosted a custom HTML webpage.

### 3. Security
- Configured Security Groups to control inbound and outbound traffic.
- Implemented Network ACL rules for subnet-level traffic control.

### 4. Monitoring
- Explored EC2 monitoring metrics using Amazon CloudWatch.
- Observed CPU utilization, network activity, and instance status checks.

### 5. Storage Management
- Created an S3 bucket and enabled versioning.
- Uploaded and managed object versions.
- Created and attached an EBS volume to EC2.
- Formatted and mounted the EBS volume in Ubuntu.

### 6. Storage Recovery
- Demonstrated recovery of an earlier S3 object version.
- Configured automatic EBS mounting using `/etc/fstab`.
- Verified EBS data persistence after rebooting the EC2 instance.

## Key Learning Outcomes

- AWS networking and infrastructure configuration.
- Linux-based EC2 administration.
- Cloud storage management and recovery.
- Basic cloud monitoring.
- AWS security configuration.

## Project Status

Completed practical implementation. Documentation and screenshots are being organized.

BY: Dharshana M.  
Focus: Cloud Computing | AWS | Linux | DevOps
