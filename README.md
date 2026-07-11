# Production-Ready Highly Available Web Application on AWS

## Overview
Designed and deployed a highly available web application on AWS using a custom VPC, private EC2 instances, an Application Load Balancer, and an Auto Scaling Group.

## Architecture

(Architecture-Diagram.png)

## AWS Services Used

- Amazon VPC
- EC2
- Application Load Balancer
- Target Group
- Auto Scaling Group
- NAT Gateway
- Internet Gateway
- Route Tables
- Security Groups
- Bastion Host
- Ubuntu
- Nginx

## Request Flow

Internet
↓
Application Load Balancer
↓
Target Group
↓
Private EC2 Instances
↓
Nginx
↓
HTML Application

## Screenshots

(Reference the images in the Screenshots folder)

## Key Learnings

- Designed a highly available VPC across two Availability Zones.
- Configured secure networking using public and private subnets.
- Implemented Bastion Host access for private EC2 instances.
- Configured an ALB with Target Groups.
- Created an AMI, Launch Template, and Auto Scaling Group.
- Demonstrated self-healing by replacing failed EC2 instances automatically.
