# Deploying a JSP Web Application with Docker to DigitalOcean

This guide explains how to build a JSP web application, package it into a Docker image, push it to Docker Hub, and deploy it on a DigitalOcean server.

> **Note**
>
> If you are using an Apple Silicon Mac (M1/M2/M3), you **must** build a multi-platform Docker image (`linux/amd64` and `linux/arm64`) so it can run on DigitalOcean (AMD64).

---

# Step 1. Create the Dockerfile

Create a file named `Dockerfile` in the root directory of your project.

```dockerfile
FROM tomcat:10.1-jdk21

# Remove default Tomcat applications
RUN rm -rf /usr/local/tomcat/webapps/*

# Copy WAR file into Tomcat
COPY target/sttpk2023-payroll.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080

CMD ["catalina.sh", "run"]
```

Your project structure should look like:

```text
sttpk2023-payroll
│
├── Dockerfile
├── pom.xml
│
└── target
    └── sttpk2023-payroll.war
```

---

# Step 2. Build the WAR File

Compile the project using Maven.

```bash
mvn clean package
```

Verify the generated WAR file.

```bash
ls target
```

Expected output:

```text
sttpk2023-payroll.war
```

---

# Step 3. Create a Docker Buildx Builder (One-Time Setup)

On macOS:

```bash
docker buildx create --name mybuilder --use
```

Verify:

```bash
docker buildx ls
```

Example:

```text
NAME/NODE       DRIVER/ENDPOINT
mybuilder *     docker-container
```

---

# Step 4. Login to Docker Hub

```bash
docker login
```

Example:

```text
Username: zhamri
Password: ********
Login Succeeded
```

---

# Step 5. Build and Push the Docker Image

Since the project is built on Apple Silicon, build a multi-platform image.

```bash
docker buildx build \
    --platform linux/amd64,linux/arm64 \
    -t zhamri/sttpk2023-payroll:0.0.1 \
    --push .
```

This command:

- Builds the Docker image
- Creates both AMD64 and ARM64 versions
- Pushes the image directly to Docker Hub

---

# Step 6. Verify the Docker Image

```bash
docker buildx imagetools inspect zhamri/sttpk2023-payroll:0.0.1
```

Expected output:

```text
Name: docker.io/zhamri/sttpk2023-payroll:0.0.1

Manifests

linux/amd64
linux/arm64
```

If both architectures appear, the image is ready for deployment.

---

# Step 7. Login to the DigitalOcean Server

```bash
ssh root@YOUR_SERVER_IP
```

Example:

```bash
ssh root@159.xxx.xxx.xxx
```

---

# Step 8. Pull the Docker Image

```bash
docker pull zhamri/sttpk2023-payroll:0.0.1
```

Verify:

```bash
docker images
```

Expected:

```text
REPOSITORY                     TAG
zhamri/sttpk2023-payroll       0.0.1
```

---

# Step 9. Run the Docker Container

```bash
docker run -d \
    --name payroll \
    --restart unless-stopped \
    -p 8080:8080 \
    zhamri/sttpk2023-payroll:0.0.1
```

Verify:

```bash
docker ps
```

Expected:

```text
CONTAINER ID   IMAGE                               STATUS
abcd1234       zhamri/sttpk2023-payroll:0.0.1      Up 5 seconds
```

---

# Step 10. Test the Application

Open:

```text
http://YOUR_SERVER_IP:8080
```

Example:

```text
http://159.xxx.xxx.xxx:8080
```

Your JSP application should appear.

---

# Step 11. Using Docker Compose (Recommended)

Create `docker-compose.yml`.

```yaml
services:

  payroll:

    image: zhamri/sttpk2023-payroll:0.0.1

    container_name: payroll

    restart: unless-stopped

    ports:
      - "8080:8080"
```

Start:

```bash
docker compose up -d
```

Stop:

```bash
docker compose down
```

---

# Step 12. Configure Nginx Reverse Proxy

Create an Nginx configuration.

```nginx
server {

    listen 80;

    server_name payroll.zhamri.com;

    location / {

        proxy_pass http://127.0.0.1:8080;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

    }

}
```

Enable the configuration.

```bash
sudo ln -s /etc/nginx/sites-available/payroll \
           /etc/nginx/sites-enabled/
```

Test:

```bash
sudo nginx -t
```

Reload Nginx.

```bash
sudo systemctl reload nginx
```

---

# Step 13. Enable HTTPS

```bash
sudo certbot --nginx -d payroll.zhamri.com
```

---

# Step 14. Deploy a New Version

Build and push version **0.0.2**.

```bash
docker buildx build \
    --platform linux/amd64,linux/arm64 \
    -t zhamri/sttpk2023-payroll:0.0.2 \
    --push .
```

On DigitalOcean:

```bash
docker pull zhamri/sttpk2023-payroll:0.0.2
```

Stop the old container.

```bash
docker stop payroll
```

Remove it.

```bash
docker rm payroll
```

Run the new version.

```bash
docker run -d \
    --name payroll \
    --restart unless-stopped \
    -p 8080:8080 \
    zhamri/sttpk2023-payroll:0.0.2
```

---

# Useful Docker Commands

## View Images

```bash
docker images
```

---

## View Running Containers

```bash
docker ps
```

---

## View All Containers

```bash
docker ps -a
```

---

## View Container Logs

```bash
docker logs payroll
```

---

## Follow Container Logs

```bash
docker logs -f payroll
```

---

## Stop a Container

```bash
docker stop payroll
```

---

## Start a Container

```bash
docker start payroll
```

---

## Restart a Container

```bash
docker restart payroll
```

---

## Remove a Container

```bash
docker rm payroll
```

---

## Remove an Image

```bash
docker rmi zhamri/sttpk2023-payroll:0.0.1
```

---

# Complete Workflow

```text
JSP Project
      │
      ▼
mvn clean package
      │
      ▼
target/sttpk2023-payroll.war
      │
      ▼
docker buildx build
      │
      ▼
Docker Hub
      │
      ▼
DigitalOcean
      │
      ▼
docker pull
      │
      ▼
docker run
      │
      ▼
Nginx Reverse Proxy
      │
      ▼
HTTPS
      │
      ▼
https://payroll.zhamri.com
```

This deployment workflow supports both **Apple Silicon (ARM64)** and **Intel/AMD64 Linux servers**, making it suitable for local development and production deployment on DigitalOcean.