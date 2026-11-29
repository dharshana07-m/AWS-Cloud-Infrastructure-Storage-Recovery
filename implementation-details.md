# AWS Implementation Details

This document provides a brief overview of the AWS services configured and tested as part of this project.

## 1. VPC & Networking

**Implementation:**
- Created a custom VPC with CIDR `10.0.0.0/16`.
- Configured public and private subnets.
- Attached an Internet Gateway.
- Created separate route tables for both subnets.
- Configured subnet associations and routing.

**Result:** Successfully established the basic AWS network infrastructure.

## 2. EC2 & Web Hosting

**Implementation:**
- Launched an Ubuntu EC2 instance in the public subnet.
- Connected to the instance using SSH.
- Installed and configured Apache.
- Hosted a custom HTML webpage.
- Verified website accessibility through a browser.

**Result:** Successfully deployed a custom webpage using EC2 and Apache.

## 3. Network Security

**Implementation:**
- Configured Security Groups to control EC2 access.
- Allowed SSH access from my IP address.
- Configured HTTP access for website availability.
- Created and associated a Network ACL with the public subnet.
- Configured inbound and outbound traffic rules.

**Result:** Practised managing network access at both instance and subnet levels.

## 4. CloudWatch Monitoring

**Implementation:**
- Observed EC2 CPU utilization.
- Checked network traffic metrics.
- Monitored instance status checks.
- Explored EBS read and write performance metrics.

**Result:** Gained practical experience in monitoring AWS resource performance.

## 5. Amazon S3 Storage & Recovery

**Implementation:**
- Created an S3 bucket named `cloudcore-s3`.
- Uploaded an HTML file.
- Enabled bucket versioning.
- Uploaded multiple versions of the same file.
- Retrieved an earlier version and restored its contents.

**Result:** Successfully demonstrated object versioning and manual file recovery.

## 6. Amazon EBS Storage

**Implementation:**
- Created an additional 2 GiB EBS volume.
- Attached it to the EC2 instance.
- Formatted it using the ext4 filesystem.
- Mounted the volume at `/data`.
- Configured automatic mounting through `/etc/fstab`.
- Verified data persistence after an EC2 reboot.

**Result:** Successfully configured additional storage and verified automatic mounting.

---

## Project Outcome

This project provided hands-on experience with AWS infrastructure, networking, security, monitoring and storage services. It also helped me improve my Linux administration skills through practical server configuration and storage management.

The implementation strengthened my understanding of how different AWS services work together in a cloud environment.
