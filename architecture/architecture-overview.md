# AWS Cloud Infrastructure Architecture

## Overview

This project uses AWS services to build a cloud infrastructure environment with networking, compute, security, monitoring, and storage components.

## Architecture Components

1. **Amazon VPC:** Provides an isolated network environment.
2. **Public Subnet:** Hosts the EC2 instance accessible through the internet.
3. **Private Subnet:** Provides a separate network segment for private resources.
4. **Internet Gateway:** Enables internet connectivity for the public subnet.
5. **Route Tables:** Control network traffic routing.
6. **Security Group:** Controls inbound and outbound traffic to the EC2 instance.
7. **Network ACL:** Provides subnet-level traffic filtering.
8. **Amazon EC2:** Runs an Ubuntu Linux server.
9. **Apache:** Hosts the custom website.
10. **Amazon S3:** Stores objects and maintains version history.
11. **Amazon EBS:** Provides persistent block storage.
12. **Amazon CloudWatch:** Displays EC2 monitoring metrics.

## Network Configuration

| Resource | Configuration |
|---|---|
| VPC | cloudcore-VPC |
| VPC CIDR | 10.0.0.0/16 |
| Public Subnet | 10.0.0.0/24 |
| Private Subnet | 10.0.1.0/24 |
| EC2 Private IP | 10.0.0.43 |

## Data Flow

Internet → Internet Gateway → Public Route Table → Public Subnet → EC2 Instance → Apache Web Server

## Storage

- S3 versioning supports recovery of earlier object versions.
- EBS provides additional block storage mounted at `/data`.
- Automatic EBS mounting is configured through `/etc/fstab`.

---
