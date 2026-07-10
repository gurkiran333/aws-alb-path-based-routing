# AWS Application Load Balancer (ALB) - Path-Based Routing with Nginx using Custom AMI

## Project Overview

This project demonstrates how to configure **AWS Application Load Balancer (ALB)** to route incoming HTTP requests to different backend EC2 instances based on URL paths.

Instead of manually installing Nginx on every EC2 instance, a **Custom AMI (Golden Image)** is created with Nginx pre-installed and enabled. New EC2 instances are launched directly from this AMI, ensuring consistent server configuration and faster deployments.

The project uses two backend servers:

- **mail-server** – Serves requests for `/mail/*`
- **web-server** – Serves requests for `/web/*`

Both servers run **Nginx** and use the default web root:

```text
/usr/share/nginx/html/
```

---

# Project Workflow

```text
Launch Base EC2 Instance
        │
        ▼
Install Nginx
        │
        ▼
Enable & Start Nginx Service
        │
        ▼
Create Custom AMI (Golden Image)
        │
        ▼
Launch Mail Server from Custom AMI
        │
        ▼
Launch Web Server from Custom AMI
        │
        ▼
Create Target Groups
        │
        ▼
Register EC2 Instances
        │
        ▼
Create Application Load Balancer
        │
        ▼
Configure Listener Rules
        │
        ▼
Test Path-Based Routing
```

---

# Why Use a Custom AMI?

A Custom AMI (Golden Image) allows every new EC2 instance to be launched with the required software already installed and configured.

Instead of repeating the same installation and configuration steps for every server, the Custom AMI provides a standardized server image.

### Benefits

- Faster EC2 provisioning
- Consistent server configuration
- Eliminates repetitive manual installation
- Reduces deployment errors
- Ideal for Launch Templates
- Supports Auto Scaling Groups
- Production-ready deployment approach

---

# Request Routing

| URL Path | Target Group | Backend Server |
|----------|--------------|----------------|
| `/mail/*` | mail-target-group | mail-server |
| `/web/*` | web-target-group | web-server |

---

# AWS Services Used

- Amazon EC2
- Amazon Machine Image (AMI)
- Application Load Balancer (ALB)
- Target Groups
- Security Groups
- Amazon VPC
- Internet Gateway
- Amazon Linux 2023
- Nginx

---

# Project Objectives

- Build a reusable Golden AMI with Nginx installed.
- Launch multiple EC2 instances using the Custom AMI.
- Configure Path-Based Routing using an Application Load Balancer.
- Route traffic to different backend servers based on URL paths.
- Verify backend health using Target Groups.
- Demonstrate a scalable deployment architecture suitable for production environments.

---

## Documentation

- [Web Server Configuration](./ec2-configuration/Web-server.md)
- [Custom AMI Creation Steps](./ec2-configuration/CustomAMI-creation-steps.md)
- [Target Group 1](./target-groups/target-group1.md)
- [Target Group 2](./target-groups/target-group2.md)
- [Application Load Balancer](./ALB.md)
- [Testing & Validation](./testing.md)

---

# Repository Structure

```text
AWS-AUTOSCALING-ALB-ROUTE-BASED/

├── README.md
│
├── diagram/
│   ├── Architecture
│   └── Workflow
│
├── ec2-configuration/
│   ├── Mail-server.md
│   ├── Web-server.md
│   └── CustomAMI-creation-steps.md
│
├── target-groups/
│   ├── target-group1.md
│   └── target-group2.md
│
├── ALB.md
└── testing.md