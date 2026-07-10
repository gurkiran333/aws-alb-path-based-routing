# Application Load Balancer (ALB)

## Overview

The **Application Load Balancer (ALB)** distributes incoming HTTP requests to backend EC2 instances based on the requested URL path.

This project uses **Path-Based Routing** to forward client requests to different Target Groups.

---

# Load Balancer Configuration

| Setting | Value |
|---------|-------|
| Load Balancer Type | Application Load Balancer |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| Listener | HTTP |
| Port | 80 |
| Availability Zones | Two Public Subnets |
| Security Group | HTTP (80), SSH (22) |

---

# Listener Configuration

| Protocol | Port | Action |
|----------|------|--------|
| HTTP | 80 | Evaluate Listener Rules |

---

# Listener Rules

## Rule 1 - Mail Server

**Condition**

```text
Path = /mail/*
```

**Action**

```text
Forward to mail-target-group
```

---

## Rule 2 - Web Server

**Condition**

```text
Path = /web/*
```

**Action**

```text
Forward to web-target-group
```

---

## Default Rule

If no listener rule matches the incoming request, the ALB returns:

```text
HTTP 404 - Not Found
```

---

# Request Routing

| Incoming Request | Target Group | Backend Server |
|------------------|--------------|----------------|
| /mail/* | mail-target-group | mail-server |
| /web/* | web-target-group | web-server |
| Any Other Path | Fixed Response | HTTP 404 |

---

# Request Flow

```text
Client Browser
        │
        ▼
Application Load Balancer
        │
        ▼
Evaluate Listener Rules
        │
        ├──────────────┐
        │              │
        ▼              ▼
    /mail/*        /web/*
        │              │
        ▼              ▼
mail-target-group  web-target-group
        │              │
        ▼              ▼
 mail-server      web-server
        │              │
        ▼              ▼
     Nginx          Nginx
        │              │
        ▼              ▼
  index.html      index.html
```

---

# Security Group Configuration

The Application Load Balancer Security Group should allow the following inbound traffic:

| Protocol | Port | Source |
|----------|------|--------|
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS *(Optional)* | 443 | 0.0.0.0/0 |

The backend EC2 Security Group should allow:

| Protocol | Port | Source |
|----------|------|--------|
| HTTP | 80 | ALB Security Group |
| SSH | 22 | Your Public IP |

---

# Validation

After configuration, verify the following:

- Application Load Balancer status is **Active**
- Both Target Groups report **Healthy**
- `http://<ALB-DNS>/mail/` loads the Mail Server page
- `http://<ALB-DNS>/web/` loads the Web Server page
- Invalid paths return **HTTP 404**

---

# Conclusion

The Application Load Balancer successfully performs **Path-Based Routing**, forwarding client requests to the appropriate backend EC2 instances based on the requested URL path.

The backend servers are launched from a **Custom AMI (Golden Image)** with Nginx pre-installed and enabled, providing a consistent and scalable deployment architecture.