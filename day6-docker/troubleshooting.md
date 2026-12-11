# Day 6 — Docker Troubleshooting Journal

## Overview

This document records actual problems encountered during the Docker Fundamentals labs, the diagnostic evidence collected, the solutions applied, and the engineering lessons learned.

The labs were performed on an Ubuntu 22.04 virtual machine using Docker Engine.

---

## Incident 1 — Docker Host Port Conflict

**Problem:** A second Nginx container failed to start.

**Original command:**

```bash
sudo docker run -d --name nginx-conflict -p 8080:80 nginx:stable
```

**Error:**

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

**Investigation:**

```bash
sudo docker ps -a
sudo ss -lntp | grep ':8080 '
sudo docker inspect -f '{{.State.Status}}' nginx-conflict
```

The existing `nginx-day6` container was already using host port 8080. The second container had been created but had not started successfully.

**Resolution:**

```bash
sudo docker rm nginx-conflict

sudo docker run -d \
  --name nginx-conflict \
  -p 8081:80 \
  nginx:stable
```

Both applications were verified using HTTP requests to ports 8080 and 8081.

**Lesson learned:** Containers can listen on the same internal port, but they cannot publish the same host IP address and TCP port simultaneously.

---

## Incident 2 — Docker Container DNS Resolution Failure

**Problem:** A temporary curl container could not resolve the hostname `web-server`.

**Failed command:**

```bash
sudo docker run --rm \
  --network bridge \
  curlimages/curl:latest \
  -I http://web-server
```

**Error:**

```text
curl: (6) Could not resolve host: web-server
```

**Investigation:**

```bash
sudo docker ps --filter name=web-server
sudo docker network inspect devops-net
```

The Nginx container was running and attached to `devops-net`, while the client had been started on Docker's default bridge network.

**Resolution:**

```bash
sudo docker run --rm \
  --network devops-net \
  curlimages/curl:latest \
  -I http://web-server
```

The HTTP request returned `200 OK`.

**Lesson learned:** User-defined Docker bridge networks provide automatic DNS resolution for connected containers. A DNS error does not necessarily mean the destination application is down.

---

## Incident 3 — Data Lost After Container Removal

**Problem:** A file created inside an Ubuntu container disappeared after the container was removed and recreated.

**Investigation:**

The original file was stored at `/root/data.txt`, inside the container's writable filesystem layer.

Stopping and restarting the original container preserved the file. Removing and recreating the container from the same image did not.

**Resolution:** Created a Docker named volume and mounted it into a container.

```bash
sudo docker volume create devops-data

sudo docker run -dit \
  --name volume-test \
  -v devops-data:/app/data \
  ubuntu:22.04 bash
```

Data written to `/app/data` survived removal of the original container.

A replacement container mounted the same volume and successfully retrieved the file.

**Lesson learned:** Container writable-layer data is removed with the container. Named volumes provide storage that can outlive individual containers.

A local named volume is not a replacement for backups.

---

## Incident 4 — Bind Mount Served Outdated Website Content

**Problem:** The Ubuntu host's `index.html` contained Version 3.0, but the Nginx container still served Version 2.0.

**Investigation:**

The host file was checked using:

```bash
grep "Deployment Version" index.html
```

The container file was checked using:

```bash
sudo docker exec bindmount-web \
  grep "Deployment Version" /usr/share/nginx/html/index.html
```

The host showed Version 3.0 while the container showed Version 2.0.

**Likely cause:** The single-file bind mount may have continued referencing the previous file object after the editor replaced the host file. The precise inode behavior was not independently verified.

**Resolution:** Recreated the disposable Nginx container with a directory bind mount.

```bash
sudo docker run -d \
  --name bindmount-web \
  -p 8084:80 \
  --mount "type=bind,source=$(pwd),target=/usr/share/nginx/html,readonly" \
  nginx:stable
```

Nginx successfully served the updated Version 3.0 HTML.

A subsequent update to Version 3.1 was verified on the host, inside the container, and through the HTTP response without rebuilding the image or restarting the container.

**Lesson learned:** Directory bind mounts are often more convenient for development workflows where editors may replace files during saving.

Troubleshooting should compare the host filesystem, container filesystem, and application response before applying changes.

---

## Incident 5 — Invalid Docker Volume Mount Path

**Problem:** Docker refused to create a container because the destination mount path was invalid.

**Error:**

```text
invalid mount path: 'app/data'
mount path must be absolute
```

**Cause:** The destination path was missing its leading slash.

**Incorrect:**

```text
-v devops-data:app/data
```

**Correct:**

```text
-v devops-data:/app/data
```

**Resolution:** Corrected the mount destination and successfully launched the container.

**Lesson learned:** Container mount destinations must be absolute filesystem paths.

---

## Incident 6 — Container Exited With Nonzero Status

**Scenario:** A disposable container's main process exited with code 1.

**Diagnostic commands:**

```bash
sudo docker ps -a
sudo docker logs failed-app
sudo docker inspect -f '{{.State.Status}} {{.State.ExitCode}}' failed-app
```

**Finding:** Exit code 1 indicated unsuccessful execution, but an exit code by itself does not identify the exact cause of a real application failure.

**Lesson learned:** Investigate application logs, startup commands, environment configuration, filesystem permissions, and relevant dependencies before attempting a repair.

---

## Incident 7 — Persistent Storage Recovery

**Scenario:** A replacement container could not find its transaction records because it had been created without the original named volume.

**Recovery command:**

```bash
sudo docker run -dit \
  --name recovery-replacement \
  --mount type=volume,source=recovery-data,target=/app/data \
  ubuntu:22.04 bash
```

**Verification:**

```bash
sudo docker exec recovery-replacement cat /app/data/transactions.txt
```

**Recovered record:**

```text
Transaction ID: TXN-1001 | Status: Completed
```

The Docker mount configuration was also verified using `docker inspect`.

**Lesson learned:** Replacement containers must explicitly attach the correct persistent storage. Recovery should be verified by reading the actual data, not merely checking that a volume exists.

---

## Troubleshooting Methodology

For future incidents, use this approach:

1. Identify the symptoms and confirm the failure.
2. Check container status and relevant exit codes.
3. Inspect application logs.
4. Examine container configuration, networks, mounts, and permissions.
5. Form a hypothesis based on evidence.
6. Test the smallest appropriate change.
7. Verify that the application works.
8. Document the root cause and resolution.

## Future Improvements

- Add automated health checks.
- Use Docker Compose to define volumes, networks, and services declaratively.
- Introduce container vulnerability scanning.
- Configure monitoring and alerting.
- Create tested backup and restoration procedures.
- Automate application validation using CI/CD.
