# Custom AMI Creation Steps (Golden AMI)

## Overview

A Custom AMI (Amazon Machine Image) is a reusable EC2 template that contains:

* Operating System configuration
* Installed packages
* Application configuration
* Security settings
* Required files and dependencies

In this project, the Custom AMI is used by the Auto Scaling Group to launch identical EC2 instances during scale-out events.

Architecture flow:

```
User Request
      |
      v
Application Load Balancer
      |
      v
Auto Scaling Group
      |
      v
Launch Template
      |
      v
Custom AMI (nginx-golden-ami)
      |
      v
New EC2 Instance
```

# Step 1: Launch Base EC2 Instance

1. Open AWS Console

2. Navigate:

```
EC2 Console
    |
    +-- Instances
        |
        +-- Launch Instance
```

3. Select:

```
AMI:
Amazon Linux 2023

Instance Type:
t2.micro / t3.micro

Key Pair:
Select existing key pair

Network:
Select VPC and Subnet

Security Group:
Allow:
- SSH (22)
- HTTP (80)
```

# Step 2: Connect to EC2 Instance

Example:

```bash
ssh -i key.pem ec2-user@<public-ip>
```

# Step 3: Install Required Software

For nginx web server:

```bash
sudo dnf update -y

sudo dnf install nginx -y
```

# Step 4: Start and Enable Nginx

Start service:

```bash
sudo systemctl start nginx
```

Enable after reboot:

```bash
sudo systemctl enable nginx
```

Check status:

```bash
systemctl status nginx
```

# Step 5: Configure Application Files

Create website page:

```bash
sudo vi /usr/share/nginx/html/index.html
```

Example:

```html
<h1>Web Server</h1>
<p>This request is served from Custom AMI.</p>
```

Validate:

```bash
curl localhost
```

# Step 6: Perform System Cleanup

Remove temporary files:

```bash
sudo yum clean all
```

Remove logs:

```bash
sudo rm -rf /var/log/*.log
```

Optional:

```bash
sudo history -c
```

# Step 7: Stop EC2 Instance

Before creating AMI:

```
EC2 Console
   |
   Instance
   |
   Stop Instance
```

Stopping the instance ensures data consistency while creating the image.

# Step 8: Create Custom AMI

Navigate:

```
EC2 Console

Instances

Select Instance

Actions

Image and Templates

Create Image
```

Provide details:

## Image Name

Example:

```
nginx-golden-ami
```

## Image Description

Example:

```
Custom AMI containing nginx web server configuration
```

## Configure Image

Root Volume:

```
Keep default
```

Click:

```
Create Image
```

# Step 9: Verify AMI Creation

Navigate:

```
EC2 Console

AMIs
```

Check:

```
Name:
nginx-golden-ami

State:
Available
```

# Step 10: Create Launch Template Using AMI

Navigate:

```
EC2 Console

Launch Templates

Create Launch Template
```

Select:

```
AMI:
nginx-golden-ami
```

Configure:

```
Instance Type:
t2.micro

Security Group:
Web Server Security Group

Key Pair:
Required key pair
```

Create Launch Template.

# Step 11: Attach Launch Template to Auto Scaling Group

Auto Scaling Group uses this Launch Template:

```
Auto Scaling Group
        |
        |
        v
Launch Template
        |
        |
        v
Custom AMI
        |
        |
        v
New EC2 Instance
```

When CPU utilization increases:

```
CloudWatch Alarm
        |
        v
Auto Scaling Policy
        |
        v
Scale Out
        |
        v
New EC2 Instance launched from nginx-golden-ami
```

# Validation

Launch a new instance from the AMI and verify:

```bash
systemctl status nginx
```

Test:

```bash
curl http://<instance-public-ip>
```

Expected output:

```
Web Server

This request is served from Custom AMI.
```

# Benefits of Custom AMI

* Faster EC2 provisioning
* Consistent server configuration
* No manual software installation
* Easy Auto Scaling integration
* Repeatable production deployments
* Reduces configuration errors
