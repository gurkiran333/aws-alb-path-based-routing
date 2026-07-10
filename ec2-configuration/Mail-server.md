# Mail Server Configuration

## Overview

The **mail-server** EC2 instance is launched using a **Custom AMI (Golden Image)** that already contains:

- Amazon Linux 2023
- Nginx installed
- Nginx service enabled
- Default web server configuration

Using a Custom AMI eliminates the need to install and configure Nginx on every new EC2 instance, resulting in faster and more consistent deployments.

---

# EC2 Details

| Setting | Value |
|---------|-------|
| Instance Name | mail-server |
| Operating System | Amazon Linux 2023 |
| AMI | nginx-golden-ami |
| Web Server | Nginx |
| Web Root | /usr/share/nginx/html |

---

# Verify Nginx Installation

Since the instance is created from the Custom AMI, verify that the Nginx service is already running.

```bash
sudo systemctl status nginx
```

Expected Output

```text
Active: active (running)
```

---

# Customize the Mail Page

Edit the default Nginx web page.

```bash
sudo vi /usr/share/nginx/html/index.html
```

Example HTML

```html
<!DOCTYPE html>
<html>
<head>
    <title>Mail Server</title>
</head>
<body>

<h1>Welcome to Mail Server</h1>

<p>This page is served from the Mail Server EC2 instance.</p>

<p>Backend: mail-server</p>

</body>
</html>
```

Save the file.

No restart is required because only static HTML content has been modified.

---

# Verify the Web Page

Open the EC2 Public IP in your browser.

```text
http://<MAIL-SERVER-PUBLIC-IP>
```

Expected Output

```text
Welcome to Mail Server
```

---

# Request Flow

```text
Client
   │
   ▼
Mail Server EC2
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
- [ ] Browser displays the Mail Server page successfully.

---

# Conclusion

The Mail Server is successfully deployed from a **Custom AMI (Golden Image)** with Nginx pre-installed and configured. This approach ensures consistent deployments and reduces the time required to provision new EC2 instances.
