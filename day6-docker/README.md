# Day 6 — Docker Fundamentals & Containerization

## Project Overview

This lab demonstrates practical Docker administration, application containerization, networking, persistent storage, image optimization, container security, and troubleshooting.

The environment consists of an Ubuntu 22.04 virtual machine running Docker Engine, with custom Nginx applications deployed using different Docker images and configurations.

The objective was to understand not only how to run containers, but also how to build, inspect, troubleshoot, secure, and maintain them.

## Technologies Used

- Ubuntu 22.04 LTS
- Docker Engine and Docker CLI
- Nginx
- Docker Buildx
- Docker bridge networking
- Docker named volumes and bind mounts
- Bash and Linux administration
- Git and GitHub

## Project Structure

```text
day6-docker/
├── custom-nginx/
│   ├── Dockerfile
│   ├── Dockerfile.nonroot
│   ├── Dockerfile.multistage
│   ├── .dockerignore
│   └── index.html
├── screenshots/
├── README.md
└── troubleshooting.md
```

## Lab 1 — Docker Installation

Installed Docker Engine on Ubuntu using Docker's official APT repository.

Verified the installation using:

```bash
sudo systemctl status docker
sudo docker version
sudo docker run hello-world
```

The `hello-world` container confirmed that Docker could download an image and execute a container successfully.

## Lab 2 — Container Lifecycle Management

Deployed an Nginx container and published its HTTP port.

```bash
sudo docker run -d \
  --name nginx-day6 \
  -p 8080:80 \
  nginx:stable
```

Practised container lifecycle operations:

```bash
sudo docker ps
sudo docker ps -a
sudo docker stop nginx-day6
sudo docker start nginx-day6
sudo docker logs nginx-day6
sudo docker inspect nginx-day6
sudo docker stats --no-stream nginx-day6
```

Verified Nginx responses using `curl`.

## Lab 3 — Container Troubleshooting

Investigated container status, logs, configuration, resource consumption, and application responses.

Learned to distinguish between a running container and a healthy, accessible application.

## Lab 4 — Port Conflict Troubleshooting

Reproduced a deployment failure when two containers attempted to publish the same host port.

The second container failed because port 8080 was already allocated.

Resolved the issue by recreating the second container with host port 8081.

```bash
sudo docker run -d \
  --name nginx-conflict \
  -p 8081:80 \
  nginx:stable
```

Verified both Nginx containers using HTTP requests.

## Lab 5 — Custom Docker Image

Created an HTML website and packaged it into a custom Nginx image.

```dockerfile
FROM nginx:stable

LABEL maintainer="Devops Lock-In"
LABEL project="Day 6 Docker Fundamentals"

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

Built and deployed the image:

```bash
sudo docker build -t devops-day6-web:v1 .

sudo docker run -d \
  --name devops-web-v1 \
  -p 8082:80 \
  devops-day6-web:v1
```

Verified that Nginx served the custom HTML content.

## Lab 6 — Image Versioning and Rollback

Created two versions of the same application.

- Version 1.0 — host port 8082
- Version 2.0 — host port 8083

Demonstrated that modifying source files does not automatically update an existing Docker image or container.

Simulated withdrawing the V2 release while confirming V1 remained available.

This illustrated foundational concepts behind versioned releases and rollback procedures.

## Lab 7 — Docker Networking

Created a user-defined bridge network.

```bash
sudo docker network create --driver bridge devops-net
```

Deployed an Nginx container without publishing a host port.

```bash
sudo docker run -d \
  --name web-server \
  --network devops-net \
  nginx:stable
```

Verified container-to-container communication using a temporary curl container.

```bash
sudo docker run --rm \
  --network devops-net \
  curlimages/curl:latest \
  -I http://web-server
```

Investigated DNS failures when a client was attached to a different Docker network.

Also practised connecting an existing container to multiple networks.

## Lab 8 — Persistent Storage

Explored the difference between a container's writable layer, named volumes, and bind mounts.

Created a named volume:

```bash
sudo docker volume create devops-data
```

Mounted the volume into an Ubuntu container and created a file.

Removed the original container, recreated a replacement with the same volume, and successfully recovered the original file.

Also used a bind mount to serve HTML files directly from the Ubuntu host.

Investigated an issue where a single-file bind mount continued exposing older content after the host file changed. Recreated the container using a directory bind mount, which successfully exposed updated content.

## Lab 9 — Image Optimization and Container Security

Created a `.dockerignore` file to exclude unnecessary files from the build context.

Studied Docker layer caching and the effect of Dockerfile instruction order.

Built a custom Nginx image using a non-root base image.

```dockerfile
FROM nginx/nginx-unprivileged:stable

LABEL project="DevOps Lock-In Day 6"
LABEL purpose="Non-root Nginx deployment"

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 8080
```

Verified that the application used UID 101 rather than UID 0.

Also implemented a multi-stage Dockerfile using Alpine Linux for a preparation stage and unprivileged Nginx for the final runtime stage.

## Lab 10 — Troubleshooting Assessment

Practised investigating containers that exit unexpectedly, diagnosing missing host port publishing, and recovering data from named volumes.

Successfully recovered a transaction record from the `recovery-data` volume after recreating a replacement container.

The exercises reinforced evidence-based troubleshooting using Docker logs, inspect, network configuration, volume mounts, and application tests.

## Security Considerations

- Avoid storing credentials in Docker images.
- Use `.dockerignore` and `.gitignore` appropriately.
- Prefer least-privilege execution where practical.
- Avoid publishing internal services unnecessarily.
- Treat container volumes as persistent storage, not automatic backups.
- Use tested, versioned images for controlled deployments.
- Investigate failures before making destructive changes.

## Key Lessons Learned

1. Docker images and containers have different lifecycles.
2. Published ports connect host networking to container ports.
3. User-defined bridge networks provide container-name DNS resolution.
4. Container writable-layer data does not survive container removal.
5. Named volumes can preserve data across container replacement.
6. Bind mounts make host files accessible to containers.
7. Docker layer caching can improve build efficiency.
8. Multi-stage builds can separate build dependencies from runtime dependencies.
9. Non-root execution supports least-privilege security.
10. Effective troubleshooting requires gathering evidence before applying fixes.

## Further Improvements

- Integrate automated container testing with GitHub Actions.
- Add container health checks.
- Use immutable image digests for reproducible deployments.
- Introduce vulnerability scanning.
- Configure multiple services with Docker Compose.
- Add automated backup and restore procedures.
- Develop monitoring and alerting for containerized workloads.

## Author

DevOps Lock-In — Hands-on Cloud and DevOps Engineering Training


---

## Lab Evidence — Screenshots

These screenshots document actual commands, deployments, troubleshooting exercises, and verification results from the Docker Fundamentals labs.

### Docker Installation and Nginx Deployment

![Docker installation](screenshots/01-docker-installation.png)

![Nginx container deployment](screenshots/02-nginx-deployment.png)

### Port Conflict Troubleshooting

![Port conflict error](screenshots/03-port-conflict.png)

![Port conflict resolved](screenshots/04-port-conflict-resolved.png)

### Custom Docker Image

![Custom image build](screenshots/05-custom-image-build.png)

### Docker Networking

![Docker network configuration](screenshots/06-docker-network.png)

![Container DNS communication](screenshots/07-container-dns-test.png)

### Persistent Storage and Bind Mounts

![Named volume recovery](screenshots/08-volume-recovery.png)

![Bind mount troubleshooting](screenshots/09-bind-mount-diagnosis.png)

![Successful bind mount update](screenshots/10-bind-mount-live-update.png)

### Dockerfile Optimization and Security

![Docker image optimization](screenshots/11-build-optimization.png)

![Non-root Nginx](screenshots/12-nonroot-nginx.png)

![Multi-stage Docker build](screenshots/13-multistage-build.png)

### Final Data Recovery Challenge

![Final storage recovery](screenshots/14-final-storage-recovery.png)

For a description of each screenshot, see [Screenshot Index](screenshots/SCREENSHOT_INDEX.md).
