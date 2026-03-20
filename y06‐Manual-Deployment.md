## Manual Deployment

### 1. Include the code below in pom.xml
```xml
    <build>
        <finalName>ROOT</finalName>
    </build>
```

### 2. Build locally
```
mvn clean package
```
You should get:
```
target/ROOT.war
```

### 3. Upload to server
```
scp target/ROOT.war root@YOUR_SERVER_IP:/tmp/
```

### 4. Then on Ubuntu server
```
sudo rm -rf /var/lib/tomcat10/webapps/ROOT
sudo rm -f /var/lib/tomcat10/webapps/ROOT.war
sudo mv /tmp/ROOT.war /var/lib/tomcat10/webapps/
```