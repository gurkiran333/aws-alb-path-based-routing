# Web Server Configuration

## Overview

The **web-server** EC2 instance is launched using a **Custom AMI (Golden Image)** that already contains:

- Amazon Linux 2023
- Nginx installed
- Nginx service enabled
- Default web server configuration

Using a Custom AMI ensures that every new EC2 instance has the same software stack and configuration, eliminating repetitive manual setup and reducing deployment time.

---

# EC2 Details

| Setting | Value |
|---------|-------|
| Instance Name | web-server |
| Operating System | Amazon Linux 2023 |
| AMI | nginx-golden-ami |
| Web Server | Nginx |
| Web Root | /usr/share/nginx/html |

---

# Verify Nginx Installation

Since the instance is launched from the Custom AMI, verify that the Nginx service is already running.

```bash
sudo systemctl status nginx
```

### Expected Output

```text
Active: active (running)
```

---

# Customize the Web Page

Edit the default Nginx web page.

```bash
sudo vi /usr/share/nginx/html/index.html
```

Replace the default content with the following example:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Web Server</title>
</head>
<body>

<h1>Welcome to Web Server</h1>

<p>This page is served from the Web Server EC2 instance.</p>

<p>Backend: web-server</p>

</body>
</html>
```

Save the file.

Since only the HTML content is modified, restarting the Nginx service is **not required**.

---

# Verify the Web Page

Open the EC2 Public IP in your browser.

```text
http://<WEB-SERVER-PUBLIC-IP>
```

### Expected Output

```text
Welcome to Web Server
```

---

# Request Flow

```text
Client
   │
   ▼
Web Server EC2
   │
   ▼
Nginx Web Server
   │
   ▼
/usr/share/nginx/html/index.html
```

---

# Validation Checklist

- [ ] EC2 instance is running.
- [ ] Instance is launched from **nginx-golden-ami**.
- [ ] Nginx service is **Active (running)**.
- [ ] `index.html` has been updated.
- [ ] Browser displays the Web Server page successfully.

---

# Conclusion

The Web Server is successfully deployed from a **Custom AMI (Golden Image)** with Nginx pre-installed and configured. This approach ensures standardized deployments, faster provisioning, and provides a solid foundation for integrating Launch Templates, Auto Scaling Groups, and Application Load Balancers in production environments.