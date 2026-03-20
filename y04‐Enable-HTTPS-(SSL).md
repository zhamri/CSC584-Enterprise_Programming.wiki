## Enable HTTPS (SSL)
### 1. Install Certbot
```
apt install certbot python3-certbot-nginx -y
```

### 2. Run
```
certbot --nginx -d csc584.yourdomain.com
```

### 3. Now your system is:
```
https://csc584.yourdomain.com
```