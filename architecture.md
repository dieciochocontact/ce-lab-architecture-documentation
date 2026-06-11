# Architecture Documentation

## Overview
Single-tier web application deployed on AWS EC2 with Apache web server. The architecture follows basic security practices with a dedicated security group restricting access by port and source IP.

## Components

### EC2 Instance
- Instance ID: i-0f23069efacb37c6a
- Instance Type: t3.micro
- AMI: Amazon Linux 2 (ami-0c02fb55956c7d316)
- Availability Zone: us-east-1a
- Public IP: 44.192.42.248
- Private IP: 172.31.63.91
- Key Pair: claveoreja

### Web Server
- Software: Apache 2.4.67
- Port: 80 (HTTP)
- Page: Displays hostname, instance ID and availability zone

### Security Group
- Name: week2-web-server-sg
- ID: sg-0d8e808730f8e81bc
- Inbound: SSH (22) from my IP, HTTP (80) from anywhere
- Outbound: All traffic allowed

### SSH Access
- Protocol: SSH via claveoreja.pem
- Config alias: bootcamp-web
- Key permissions: 400

## Network Flow

```mermaid
graph LR
    A[Internet] -->|HTTP port 80| B[Security Group]
    C[My IP] -->|SSH port 22| B
    B --> D[EC2 Instance]
    D --> E[Apache Web Server]
```

## Availability
- Single instance, single availability zone
- No load balancer
- No auto scaling
- No multi-AZ redundancy