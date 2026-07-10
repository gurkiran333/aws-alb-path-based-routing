# Target Group 1 - Mail Server

## Overview

This target group is responsible for forwarding incoming HTTP requests from the Application Load Balancer (ALB) to the **Mail Server EC2 instance**.

The EC2 instance is launched using a **Custom AMI (Golden Image)** with Nginx pre-installed and configured.

---

## Target Group Configuration

| Setting | Value |
|---------|-------|
| Target Group Name | mail-target-group |
| Target Type | Instance |
| Protocol | HTTP |
| Port | 80 |
| VPC | Your VPC |
| Health Check Protocol | HTTP |
| Health Check Path | / |
| Success Codes | 200 |

---

## Registered Target

| Resource | Value |
|----------|-------|
| EC2 Instance | mail-server |
| Operating System | Amazon Linux 2023 |
| Web Server | Nginx |
| AMI | nginx-golden-ami |
| Instance State | Running |
| Health Status | Healthy |

---

## Health Check

The Application Load Balancer continuously performs health checks on the Mail Server.

Health Check Configuration:

- Protocol: HTTP
- Port: Traffic Port (80)
- Path: `/`
- Healthy Threshold: 5
- Unhealthy Threshold: 2
- Timeout: 5 Seconds
- Interval: 30 Seconds

When the instance returns an HTTP **200 OK** response, it is marked as **Healthy** and begins receiving traffic.

---

## Request Flow

```
Client Request
        │
        ▼
Application Load Balancer
        │
Path = /mail/*
        │
        ▼
mail-target-group
        │
        ▼
mail-server
        │
        ▼
Nginx
        │
        ▼
/usr/share/nginx/html/index.html
```
---

## Validation

Verify that the target status is **Healthy** from the AWS Console.

Expected Result:

- Target State: Healthy
- Health Check: Passing
- Port: 80
- Protocol: HTTP