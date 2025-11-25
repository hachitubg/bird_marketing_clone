
# Deployment Guide for bird_marketing_clone

This README provides full instructions for deploying the cloned website on your VPS, running it on a custom port, updating it via Git, and managing NGINX.

---

## 📁 Project Structure

Your deployed website is located at:

```
/var/www/bird_marketing_clone/bird.marketing/index.html
```

This is the file that will be served when accessing your server IP + port.

---

# ✅ 1. Clone the Project onto the VPS

SSH into your VPS:

```bash
ssh root@YOUR_SERVER_IP
```

Go to the web directory:

```bash
cd /var/www/
```

Clone your repository:

```bash
git clone git@github.com:hachitubg/bird_marketing_clone.git
```

If your VPS has no SSH key added to GitHub:

```bash
ssh-keygen -t ed25519 -C "root@server"
cat ~/.ssh/id_ed25519.pub
```

Add the key into GitHub → Deploy Keys  
Then clone again.

---

# ✅ 2. Configure NGINX to Serve the Site on a Custom Port (e.g., 8899)

Create a new NGINX config file:

```bash
sudo nano /etc/nginx/sites-available/birdclone
```

Paste:

```nginx
server {
    listen 8899;
    server_name _;

    root /var/www/bird_marketing_clone/bird.marketing;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Activate the site:

```bash
sudo ln -s /etc/nginx/sites-available/birdclone /etc/nginx/sites-enabled/
```

Test and reload NGINX:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Allow firewall port (if UFW enabled):

```bash
sudo ufw allow 8899
```

Access site:

```
http://YOUR_SERVER_IP:8899
```

---

# 🧯 3. How to Stop the Website

## ❌ Stop all NGINX (all websites go offline)

```bash
sudo systemctl stop nginx
```

## ❌ Only disable the test site (port 8899)

Remove symlink:

```bash
sudo rm /etc/nginx/sites-enabled/birdclone
sudo systemctl reload nginx
```

Re-enable later:

```bash
sudo ln -s /etc/nginx/sites-available/birdclone /etc/nginx/sites-enabled/
sudo systemctl reload nginx
```

---

# 🔄 4. Restart or Reload NGINX

### 🔥 Restart (stop + start again):

```bash
sudo systemctl restart nginx
```

### 🔁 Reload (recommended):

```bash
sudo systemctl reload nginx
```

Reload is smoother and does **not interrupt** existing users.

---

# 🚀 5. Updating the Website After Code Changes (Git Pull)

When you update your code locally and push to GitHub, on the VPS run:

```bash
cd /var/www/bird_marketing_clone
git pull
sudo systemctl reload nginx
```

This applies changes immediately.

If SSH agent not active:

```bash
eval $(ssh-agent -s)
ssh-add ~/.ssh/id_ed25519
git pull
```

---

# ⚡ 6. Optional: Auto-Deploy Script

Create `deploy.sh`:

```bash
nano /var/www/bird_marketing_clone/deploy.sh
```

Paste:

```bash
#!/bin/bash
cd /var/www/bird_marketing_clone
git pull
sudo systemctl reload nginx
echo "Deployment completed!"
```

Make it executable:

```bash
chmod +x /var/www/bird_marketing_clone/deploy.sh
```

Run anytime:

```bash
./deploy.sh
```

---

# 🎉 Done!

Your cloned site now:
- Runs on a dedicated port  
- Can be updated instantly via Git  
- Is isolated from your main website  

If you need HTTPS, CI/CD, or multiple environments (staging → production), just ask!
