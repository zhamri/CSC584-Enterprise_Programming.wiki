## How to change Tomcat Port

### 1. Open Tomcat configuration
```
sudo vim /etc/tomcat10/server.xml
```

### 2. Find the Connector (8080)
Search for this line:
```xml
<Connector port="8080" protocol="org.apache.coyote.http11.Http11NioProtocol"
```

### 3. Change port to 6060
Modify it to:
```xml
<Connector port="6060" protocol="org.apache.coyote.http11.Http11NioProtocol"
```

### 4. Restart Tomcat
```
sudo systemctl restart tomcat10
```

### 5. Verify new port
```
ss -tulnp | grep 6060
```
You should see:
```
0.0.0.0:6060
```

### 6. Access in browser
```
http://YOUR_SERVER_IP:6060
```

