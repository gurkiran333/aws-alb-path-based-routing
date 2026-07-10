# Testing and Validation

This section verifies that the AWS infrastructure has been configured correctly and that the Application Load Balancer successfully routes requests to the appropriate backend servers.

---

# Test 1 - Verify Nginx Service

Log in to both EC2 instances and verify that the Nginx service is running.

```bash
sudo systemctl status nginx
```

Expected Output

```text
Active: active (running)
```

---

# Test 2 - Verify Target Group Health

Navigate to:

AWS Console

→ EC2
→ Target Groups
→ Targets

Verify both instances display the following status:

```text
Healthy
```

---

# Test 3 - Verify Application Load Balancer

Navigate to:

AWS Console

→ EC2

→ Load Balancers

Confirm:

- Load Balancer State: Active
- Listener: HTTP (Port 80)

Copy the ALB DNS Name.

Example

```text
http://<ALB-DNS>
```

---

# Test 4 - Verify Mail Server Routing

Open your browser and visit:

```text
http://<ALB-DNS>/mail/
```

Expected Result

```text
Welcome to Mail Server
```

The request should be forwarded to:

- Mail Target Group
- mail-server EC2 Instance

---

# Test 5 - Verify Web Server Routing

Open:

```text
http://<ALB-DNS>/web/
```

Expected Result

```text
Welcome to Web Server
```

The request should be forwarded to:

- Web Target Group
- web-server EC2 Instance

---

# Test 6 - Verify Invalid Route

Open:

```text
http://<ALB-DNS>/test
```

Expected Result

```text
404 Not Found
```

This confirms that only the configured listener rules are forwarding traffic.

---

# Security Group Verification

Verify that the following inbound rules are configured.

| Protocol | Port | Source |
|----------|------|--------|
| SSH | 22 | Your Public IP |
| HTTP | 80 | 0.0.0.0/0 |

---

# Request Flow Validation

```text
Client Browser
        │
        ▼
Application Load Balancer
        │
        ▼
Listener Rule
        │
        ▼
Target Group
        │
        ▼
EC2 Instance
        │
        ▼
Nginx Web Server
        │
        ▼
index.html
```

---

# Validation Checklist

- [ ] Nginx service is running on both EC2 instances.
- [ ] Both Target Groups report **Healthy**.
- [ ] Application Load Balancer status is **Active**.
- [ ] `/mail/` routes to **mail-server**.
- [ ] `/web/` routes to **web-server**.
- [ ] Invalid URLs return **404 Not Found**.
- [ ] Security Group allows HTTP (80) and SSH (22).

---

# Conclusion

The successful completion of these validation steps confirms that:

- Nginx is correctly configured on both EC2 instances.
- Both backend servers were launched successfully from the **Custom AMI (Golden Image)**.
- The Application Load Balancer performs Path-Based Routing as expected.
- Target Groups are healthy and capable of serving client requests.
- The deployment is ready for integration with Launch Templates and Auto Scaling Groups in future enhancements.