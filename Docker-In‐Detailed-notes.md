Worked for 1m 57s

### Docker – Complete DevOps Engineering Handbook

Level: Beginner to Advanced Target experience: 4–8 years Focus: DevOps, Cloud Engineering, SRE, Production Support and Interviews Practice environment: Windows, Docker Desktop, Linux, AWS EC2 and Kubernetes Kind

### Table of contents

| Chapter | Topic                                    |
| ------- | ---------------------------------------- |
| 1       | Docker fundamentals                      |
| 2       | Docker architecture and internal working |
| 3       | Images, containers and lifecycle         |
| 4       | Dockerfile and image building            |
| 5       | Docker networking                        |
| 6       | Docker storage and volumes               |
| 7       | Installation and configuration           |
| 8       | Important Docker commands                |
| 9       | Docker Compose                           |
| 10      | Advanced Docker concepts                 |
| 11      | Production architecture and deployment   |
| 12      | Docker security                          |
| 13      | Monitoring and observability             |
| 14      | 20 production troubleshooting scenarios  |
| 15      | 10 practical hands-on labs               |
| 16      | Integration with DevOps tools            |
| 17      | Interview preparation                    |
| 18      | Best practices and technology comparison |
| 19      | Revision notes and cheat sheet           |
| 20      | Learning roadmap                         |

### Chapter 1: Docker fundamentals

### 1.1 What is Docker?

Docker is a containerization platform used to build, package, distribute and run applications in isolated environments called containers.

A container packages an application with its dependencies, libraries and runtime so that it can run consistently across different compatible environments.

Build an image once and run it across compatible environments.

### 1.2 Why do we need Docker?

Imagine a Python application requires Python 3.12, FastAPI and several external libraries.

Without Docker, developers and infrastructure engineers must install and configure these dependencies separately on every server.

| Problem without Docker                      | Solution with Docker                   |
| ------------------------------------------- | -------------------------------------- |
| Different software versions                 | Dependencies packaged inside the image |
| Application works only on developer machine | Consistent runtime environment         |
| Dependency conflicts                        | Container isolation                    |
| Complex deployments                         | Image-based deployments                |
| Slow environment provisioning               | Quick container creation               |
| Difficult rollback                          | Deploy a previous image version        |
| Inconsistent configuration                  | Standardized Dockerfiles               |

### 1.3 Docker vs virtual machine

| Feature          | Virtual machine          | Docker container      |
| ---------------- | ------------------------ | --------------------- |
| Operating system | Separate guest OS        | Shared kernel         |
| Startup          | Generally slower         | Generally faster      |
| Size             | Often GBs                | Often MBs to GBs      |
| Resource usage   | Higher overhead          | Lower overhead        |
| Isolation        | Hardware virtualization  | OS-level isolation    |
| Portability      | VM image                 | Container image       |
| Main use         | Infrastructure isolation | Application packaging |

Important: Docker containers are not lightweight virtual machines. They are isolated processes using the host operating system kernel, or the Linux VM kernel in Docker Desktop.

### 1.4 Advantages and disadvantages

| Advantages                     | Disadvantages                            |
| ------------------------------ | ---------------------------------------- |
| Faster deployments             | Shared-kernel security concerns          |
| Consistent environments        | Persistent storage needs planning        |
| Efficient resource utilization | Networking can become complex            |
| Easy CI/CD integration         | Container images need patching           |
| Easy application rollback      | Standalone Docker lacks cluster-level HA |
| Application portability        | Requires monitoring and maintenance      |

### 1.5 Real-world use cases

* Deploying microservices and REST APIs.

* Running Jenkins build agents.

* Creating consistent development environments.

* Running RAG applications and AI inference services.

* Packaging Python, Java, Node.js and Go applications.

* Running automated testing environments.

* Building container images for Kubernetes, EKS and OpenShift.

### Chapter 2: Docker architecture and internal working

### 2.1 Complete Docker architecture

Simplified Docker Engine runtime architecture. runc creates the container process and normally exits after startup.

### 2.2 Docker components

| Component         | Responsibility                                             |
| ----------------- | ---------------------------------------------------------- |
| Docker CLI        | Accepts Docker commands                                    |
| Docker API        | Communication interface                                    |
| Docker daemon     | Manages Docker objects                                     |
| containerd        | Manages container execution and lifecycle                  |
| containerd-shim   | Supervises container processes and handles exit status     |
| runc              | Creates containers according to OCI runtime specifications |
| BuildKit          | Builds and optimizes container images                      |
| Docker registry   | Stores and distributes images                              |
| Docker images     | Application packaging                                      |
| Docker containers | Runnable instances of images                               |
| Docker networks   | Container connectivity                                     |
| Docker volumes    | Persistent data storage                                    |
| Linux kernel      | Process isolation and resource management                  |

Docker Engine follows a client-server architecture. The CLI communicates with the daemon through an API. Docker Docs +1

### 2.3 What happens when you execute docker run?

Example:

```bash
docker run -d --name web -p 8080:80 nginx:alpine
```

1

Docker CLI

Receives the docker run command

2

Docker API

Sends a request to dockerd

3

Docker daemon

Checks whether the image exists locally

4

Container registry

Downloads missing image layers if required

5

Container setup

Creates filesystem, networking and container configuration

6

containerd and shim

Coordinate container runtime execution

7

runc

Creates namespaces, cgroups and starts the application

8

Running container

Nginx begins serving requests

Docker normally pulls an image if it is missing locally. You can change this behavior using `--pull`.

### 2.4 Linux namespaces

Namespaces provide isolation between containers.

Each container can have its own view of processes, networking and other operating system resources.

| Namespace | Purpose                               |
| --------- | ------------------------------------- |
| PID       | Process isolation                     |
| NET       | Network interfaces, routing and ports |
| MNT       | Filesystem mount isolation            |
| UTS       | Hostname isolation                    |
| IPC       | Inter-process communication isolation |
| USER      | User and group ID mapping             |
| CGROUP    | Cgroup hierarchy visibility           |
| TIME      | Selected system clock isolation       |

User namespace isolation is configurable and is not necessarily enabled for every default Docker container.

Example:

```bash
docker run -d --name web1 nginx:alpine
docker exec web1 ps
```

The container generally sees its own processes rather than all processes running on the host.

### 2.5 Control groups — cgroups

Cgroups control and account for resource consumption.

Without resource limits, a container can potentially consume a large portion of the host's available resources.

```bash
docker run -d --name limited \
  --memory=512m \
  --cpus=1 \
  --pids-limit=100 \
  nginx:alpine
```

| Parameter        | Meaning                         |
| ---------------- | ------------------------------- |
| --memory=512m    | Memory limit                    |
| --cpus=1         | CPU quota equivalent to one CPU |
| --pids-limit=100 | Maximum number of tasks         |

Interview question: What is the difference between namespaces and cgroups?

Namespaces provide resource isolation and determine what a container can see. Cgroups manage resource consumption, such as CPU and memory. Docker uses both to create isolated and resource-controlled application environments.

### Chapter 3: Docker images and containers

### 3.1 Image vs container

An image is a read-only application template. A container is an instance created from that image, normally with its own writable layer.

Docker uses a layered filesystem. With an OverlayFS-based implementation, changes to an existing image file can trigger a copy-up into the writable layer.

The underlying storage implementation depends on the Docker configuration and image store.

### 3.2 Container lifecycle

| Command        | Action                             |
| -------------- | ---------------------------------- |
| docker create  | Creates container without starting |
| docker start   | Starts an existing container       |
| docker run     | Creates and starts a new container |
| docker stop    | Requests graceful shutdown         |
| docker kill    | Sends a signal, SIGKILL by default |
| docker pause   | Suspends container processes       |
| docker unpause | Resumes container processes        |
| docker restart | Stops and starts the container     |
| docker rm      | Removes a container                |

### 3.3 Image naming convention

```text
registry/repository:tag
```

Example:

```text
docker.io/library/nginx:alpine
```

| Part       | Value     |
| ---------- | --------- |
| Registry   | docker.io |
| Namespace  | library   |
| Repository | nginx     |
| Tag        | alpine    |

An image tag is mutable. An image digest identifies specific image content.

For production, use controlled release tags or digest-pinned images rather than relying only on `latest`.

### 3.4 Image and container inspection

```bash
docker images
docker image history nginx:alpine
docker image inspect nginx:alpine
docker ps
docker ps -a
docker inspect web
```

To find when an image was created:

```bash
docker image inspect nginx:alpine \
  --format '{{.Created}}'
```

To find when a container started:

```bash
docker inspect web \
  --format '{{.State.StartedAt}}'
```

Image creation time, container creation time and container start time are three different values.

### Chapter 4: Dockerfile and image building

### 4.1 What is a Dockerfile?

A Dockerfile is a text file containing instructions used to build a container image.

### 4.2 Dockerfile instructions

| Instruction | Purpose                                            |
| ----------- | -------------------------------------------------- |
| FROM        | Select base image                                  |
| RUN         | Execute build-time commands                        |
| COPY        | Copy files into image                              |
| ADD         | Copy files with additional supported features      |
| WORKDIR     | Set working directory                              |
| ENV         | Set environment variables                          |
| ARG         | Define build-time arguments                        |
| EXPOSE      | Document application ports                         |
| CMD         | Define default command or arguments                |
| ENTRYPOINT  | Define primary executable                          |
| USER        | Select runtime user                                |
| VOLUME      | Declare volume mount point                         |
| LABEL       | Add image metadata                                 |
| HEALTHCHECK | Configure container health checking                |
| STOPSIGNAL  | Configure shutdown signal                          |
| SHELL       | Override default shell for shell-form instructions |
| ONBUILD     | Define downstream build triggers                   |

### 4.3 Practical Python Dockerfile

Project structure:

```text
docker-app/
├── app.py
├── requirements.txt
├── Dockerfile
└── .dockerignore
```

app.py

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Docker application running"}

@app.get("/health")
def health():
    return {"status": "healthy"}
```

requirements.txt

```text
fastapi
uvicorn
```

Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN useradd --uid 10001 --create-home appuser

USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

.dockerignore

```text
.git
.env
__pycache__
*.pyc
.venv
```

Explanation:

| Instruction     | What happens                       |
| --------------- | ---------------------------------- |
| FROM            | Uses a Python base image           |
| WORKDIR         | Creates or selects /app            |
| First COPY      | Copies dependency information      |
| RUN pip install | Installs libraries during build    |
| Second COPY     | Copies application code            |
| USER            | Avoids running application as root |
| EXPOSE          | Documents port 8000                |
| HEALTHCHECK     | Checks HTTP application health     |
| CMD             | Starts Uvicorn                     |

Build and deploy:

```bash
docker build -t python-app:v1 .
docker run -d --name python-app -p 8080:8000 python-app:v1
```

Verify:

```bash
docker ps
docker logs python-app
curl http://localhost:8080/health
```

Illustrative expected application response:

```json
{"status":"healthy"}
```

On Windows PowerShell, use `curl.exe` if `curl` resolves to a PowerShell alias.

### 4.4 CMD vs ENTRYPOINT vs RUN

| RUN                        | CMD                          | ENTRYPOINT                      |
| -------------------------- | ---------------------------- | ------------------------------- |
| Build time                 | Container startup            | Container startup               |
| Installs or prepares files | Default command or arguments | Main executable                 |
| Executes during build      | Easily overridden            | Can override using --entrypoint |

Example:

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

Default execution:

```bash
python app.py
```

If you execute:

```bash
docker run my-image other.py
```

The resulting command is:

```bash
python other.py
```

### 4.5 Docker build cache

FROM python:3.12-slim

Cached layer can be reused

COPY requirements.txt .

Cached layer can be reused

RUN pip install -r requirements.txt

Cached layer can be reused

COPY app.py .

Affected by source change

CMD \[...\]

Affected by source change

Illustration of a rebuild when only app.py changes. Exact cache behavior depends on the builder and inputs.

Install dependencies before copying frequently changing source code. This helps prevent unnecessary dependency installation.

### 4.6 Multi-stage Docker build

Multi-stage builds separate the build environment from the runtime environment.

```dockerfile
FROM golang:1.25 AS builder

WORKDIR /src

COPY main.go .

RUN CGO_ENABLED=0 go build -o /server main.go

FROM alpine:3

COPY --from=builder /server /server

USER 10001:10001

EXPOSE 8080

ENTRYPOINT ["/server"]
```

Benefits include smaller images, faster distribution and reduced attack surface because unnecessary build tools are excluded from the final image.

### 4.7 Advanced image-building concepts

| Concept               | Purpose                                                      |
| --------------------- | ------------------------------------------------------------ |
| BuildKit              | Modern image-building engine                                 |
| Buildx                | Extended interface for BuildKit                              |
| Build context         | Files available to the builder                               |
| Build arguments       | Build-time configuration                                     |
| Multi-stage builds    | Reduce final image size                                      |
| Cache mounts          | Reuse dependency caches                                      |
| Secret mounts         | Access secrets during builds without baking them into images |
| Multi-platform builds | Build images for multiple CPU architectures                  |
| Distroless images     | Reduce unnecessary runtime packages                          |
| Image manifest        | Describes image configuration and layers                     |
| Manifest index        | References platform-specific images                          |
| OCI                   | Standard specifications for container images and runtimes    |

Build an image without using the existing build cache:

```bash
docker build --no-cache -t myapp:v2 .
```

Build while checking for updated base images:

```bash
docker build --pull -t myapp:v2 .
```

Build for multiple architectures and publish to a registry you control:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t yourusername/myapp:v1 \
  --push .
```

Multi-platform builds are useful when applications run on both Intel-based EC2 instances and ARM-based AWS Graviton instances. Docker Docs +1

### Chapter 5: Docker networking

Docker networking is one of the most important topics for DevOps and SRE interviews.

### 5.1 Complete Docker network architecture

Illustrative native Linux bridge networking architecture. Docker Desktop adds a VM and host-side forwarding mechanisms.

### 5.2 Docker networking components

| Component           | Responsibility                                                       |
| ------------------- | -------------------------------------------------------------------- |
| Network namespace   | Provides isolated network environment                                |
| Docker bridge       | Connects containers on the same network                              |
| veth pair           | Connects container network namespace to host-side networking         |
| Container interface | Network interface inside container                                   |
| IPAM                | Allocates and manages container IP addresses                         |
| Routing table       | Determines next hop                                                  |
| NAT                 | Translates source or destination addresses                           |
| iptables/nftables   | Implements firewall and forwarding rules, depending on configuration |
| Embedded DNS        | Resolves container names on user-defined networks                    |
| Port publishing     | Makes container services accessible through host ports               |

### 5.3 Docker network types

1\. Bridge network

Multiple containers communicate on the same Docker host.

2\. Host network

Container shares host networking without normal network namespace isolation.

3\. Overlay network

Connects containers across multiple Docker hosts using Swarm networking.

| Network driver | Use case                                                      |
| -------------- | ------------------------------------------------------------- |
| Bridge         | Single-host container communication                           |
| Host           | Direct access to host networking                              |
| None           | Disable normal container networking                           |
| Overlay        | Multi-host Docker Swarm communication                         |
| Macvlan        | Give containers distinct MAC addresses on an external network |
| IPvlan         | Integrate containers with external IP networks                |

Bridge is the normal default for standalone Linux containers. User-defined bridge networks are generally preferred over the built-in default bridge for application communication. Docker Docs +1

### 5.4 Complete inbound traffic flow

Execute:

```bash
docker run -d --name web -p 8080:80 nginx:alpine
```

Client browser

Host IP : 8080

Host firewall / destination NAT

Docker bridge

Container veth interface

Container IP : 80

Nginx application

When the request reaches the host port, Docker's normal Linux bridge networking rules translate and forward it to the container IP and port.

The response returns through the networking stack, with connection tracking handling the corresponding NAT translation.

### 5.5 Outbound traffic flow

```text
Container application
        ↓
Container eth0
        ↓
veth pair
        ↓
Docker bridge gateway
        ↓
Host routing table
        ↓
SNAT / masquerading
        ↓
Host network interface
        ↓
Internet / external service
```

In standard bridge networking, external services generally see the host's outgoing IP rather than the internal container IP.

### 5.6 Port mapping

### Interactive Docker port mapping

Host port

Container port

Publish on all host interfaces

Publish on localhost only

docker run -d -p 8080:80 nginx:alpine

 Copy commandNginx normally listens on port 80. Changing the container port requires the application to listen on that port.

| Command              | Meaning                                                    |
| -------------------- | ---------------------------------------------------------- |
| -p 8080:80           | Host 8080 to container 80                                  |
| -p 9090:8000         | Host 9090 to container 8000                                |
| -P                   | Publish exposed ports to automatically assigned host ports |
| EXPOSE 80            | Documents intended container port                          |
| -p 127.0.0.1:8080:80 | Publish only on host loopback                              |

EXPOSE does not publish a port. Publishing a port normally makes it accessible through host interfaces unless a specific binding address is configured. Docker Docs

### 5.7 Container-to-container communication

Create a custom network:

```bash
docker network create app-network
```

Create two containers:

```bash
docker run -d --name frontend --network app-network nginx:alpine

docker run -d --name backend --network app-network nginx:alpine
```

Test connectivity:

```bash
docker exec frontend ping -c 3 backend
docker exec frontend wget -qO- http://backend:80
```

Expected: the backend name resolves and the HTTP request returns the Nginx welcome page.

Docker provides embedded DNS on user-defined networks. Containers can communicate using container names and network aliases instead of hardcoded IP addresses.

### 5.8 Networking troubleshooting commands

| Command                                        | Purpose                                  |
| ---------------------------------------------- | ---------------------------------------- |
| docker network ls                              | List networks                            |
| docker network inspect app-network             | Inspect connected containers and subnet  |
| docker port frontend                           | Check published ports                    |
| docker inspect frontend                        | Check container configuration            |
| docker exec frontend ip addr                   | Check network interfaces, if tool exists |
| docker exec frontend ip route                  | Check routes, if tool exists             |
| docker exec frontend cat /etc/resolv.conf      | Check DNS configuration                  |
| docker network connect app-network frontend    | Attach container to network              |
| docker network disconnect app-network frontend | Detach container from network            |
| ss -lntp                                       | Check listening ports on Linux host      |

### Chapter 6: Docker storage and volumes

### 6.1 Docker storage types

| Storage type   | Persistence                        | Use case                            |
| -------------- | ---------------------------------- | ----------------------------------- |
| Writable layer | Until container is removed         | Temporary application files         |
| Named volume   | Independent of container lifecycle | Database and application data       |
| Bind mount     | Stored at specified host path      | Local development and configuration |
| tmpfs          | Temporary memory-backed storage    | Temporary sensitive or scratch data |

### 6.2 Named volume

```bash
docker volume create app-data
```

Write data:

```bash
docker run --rm -v app-data:/data alpine sh -c "echo Hello-Docker > /data/test.txt"
```

Read data from a different container:

```bash
docker run --rm -v app-data:/data alpine cat /data/test.txt
```

Expected output:

```text
Hello-Docker
```

The first container was removed, but its data remained available through the named volume.

### 6.3 Bind mount

Windows PowerShell:

```powershell
docker run -d --name website -p 8080:80 --mount "type=bind,source=$($PWD.Path),target=/usr/share/nginx/html,readonly" nginx:alpine
```

Linux:

```bash
docker run -d --name website \
  -p 8080:80 \
  --mount type=bind,source="$(pwd)",target=/usr/share/nginx/html,readonly \
  nginx:alpine
```

Files in the current host directory are accessible inside the container.

### 6.4 Volume vs bind mount

| Volume                                    | Bind mount                               |
| ----------------------------------------- | ---------------------------------------- |
| Managed by Docker                         | Managed by host administrator            |
| Better portability                        | Dependent on host paths                  |
| Recommended for many persistent workloads | Useful for development and configuration |
| Access through volume name                | Access through filesystem path           |

Volumes are generally preferred when persistent data should be managed independently of container instances. Docker Docs

### 6.5 Docker storage paths

| Component                 | Typical native Linux location |
| ------------------------- | ----------------------------- |
| Docker configuration      | /etc/docker/daemon.json       |
| Docker data               | /var/lib/docker               |
| Local named volumes       | /var/lib/docker/volumes       |
| Classic OverlayFS storage | /var/lib/docker/overlay2      |
| containerd data           | /var/lib/containerd           |

Important version update: Docker Engine 29.0 and later uses the containerd image store by default on fresh installations. Older or upgraded environments may continue using classic storage drivers such as `overlay2`.

Do not assume that every Docker image is stored in `/var/lib/docker/overlay2`. Docker Docs +1

Check your environment:

```bash
docker info
docker system df -v
```

On Windows Docker Desktop, Linux container data resides within the Docker-managed Linux environment.

### Chapter 7: Installation and configuration

### 7.1 Docker Desktop on Windows

For your Windows laptop, Docker Desktop with WSL 2 is a suitable environment for Linux container practice.

Check WSL:

```powershell
wsl --status
wsl --version
wsl -l -v
```

Install WSL if required:

```powershell
wsl --install
```

Download [Docker Desktop for Windows](https://docs.docker.com/desktop/setup/install/windows-install/?utm_source=chatgpt.com).

Enable the WSL 2 engine in Docker Desktop settings, start Docker Desktop and verify:

```powershell
docker version
docker info
docker compose version
docker buildx version
docker run --rm hello-world
```

Docker Desktop includes the Docker CLI, Engine, Compose and Buildx. Docker Docs +1

### 7.2 Docker installation on Ubuntu

After configuring the official Docker APT repository using the [Ubuntu installation guide](https://docs.docker.com/engine/install/ubuntu/?utm_source=chatgpt.com), install the required packages:

```bash
sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Enable the Docker service:

```bash
sudo systemctl enable --now docker
```

Verify:

```bash
sudo systemctl status docker
sudo docker run --rm hello-world
```

Optionally allow your user to access Docker without sudo:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

The Docker group grants effectively root-level privileges on a standard rootful Docker installation. Only trusted users should be added to it.

### 7.3 Amazon Linux 2023 EC2

```bash
sudo dnf install -y docker
sudo systemctl enable --now docker
sudo docker version
sudo docker run --rm hello-world
```

Configure EC2 security groups to permit only required application traffic.

### 7.4 Docker daemon configuration

Example `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "live-restore": true
}
```

| Setting      | Purpose                                                                       |
| ------------ | ----------------------------------------------------------------------------- |
| log-driver   | Select logging mechanism                                                      |
| max-size     | Maximum size before log rotation                                              |
| max-file     | Number of rotated log files retained                                          |
| live-restore | Helps keep running containers available during supported daemon interruptions |

Validate on native Linux:

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
```

Apply configuration during an approved maintenance window:

```bash
sudo systemctl restart docker
```

Existing containers generally retain their original logging configuration until recreated. Live restore also has limitations and does not protect against host failure. Docker Docs +1

### Chapter 8: Important Docker commands

### 8.1 Container management

| Command                    | Purpose                            |
| -------------------------- | ---------------------------------- |
| docker ps                  | Running containers                 |
| docker ps -a               | All containers                     |
| docker ps -q               | Running container IDs              |
| docker ps -s               | Container size information         |
| docker run -d nginx        | Run in background                  |
| docker run -it ubuntu bash | Interactive shell                  |
| docker start web           | Start existing container           |
| docker stop web            | Gracefully stop container          |
| docker restart web         | Restart container                  |
| docker rm web              | Remove stopped container           |
| docker rm -f web           | Force remove container             |
| docker rename web web-new  | Rename container                   |
| docker top web             | View container processes           |
| docker wait web            | Wait for exit and return exit code |
| docker diff web            | Show filesystem changes            |

### 8.2 Image management

| Command                       | Purpose                |
| ----------------------------- | ---------------------- |
| docker images                 | List local images      |
| docker pull nginx:alpine      | Download image         |
| docker build -t app:v1 .      | Build image            |
| docker tag app:v1 app:v2      | Add another image tag  |
| docker push user/app:v1       | Upload image           |
| docker rmi app:v1             | Remove image reference |
| docker image history app:v1   | Display image history  |
| docker save -o app.tar app:v1 | Export image archive   |
| docker load -i app.tar        | Load image archive     |
| docker image inspect app:v1   | Show image metadata    |

### 8.3 Troubleshooting and monitoring

| Command                       | Purpose                        |
| ----------------------------- | ------------------------------ |
| docker logs web               | Application logs               |
| docker logs -f web            | Follow logs                    |
| docker logs --tail 100 web    | Last 100 log lines             |
| docker logs --since 10m web   | Recent logs                    |
| docker inspect web            | Detailed container information |
| docker stats                  | Live resource usage            |
| docker stats --no-stream      | Resource usage snapshot        |
| docker events                 | Live Docker events             |
| docker exec -it web sh        | Open container shell           |
| docker cp web:/tmp/file.txt . | Copy file from container       |
| docker system df -v           | Docker disk utilization        |

### 8.4 Docker cleanup

| Command                | Removes                                 |
| ---------------------- | --------------------------------------- |
| docker container prune | Stopped containers                      |
| docker image prune     | Dangling images                         |
| docker image prune -a  | Images not associated with containers   |
| docker network prune   | Unused networks                         |
| docker builder prune   | Unused build cache                      |
| docker volume prune    | Eligible unused volumes                 |
| docker system prune    | Multiple categories of unused resources |

Never execute aggressive cleanup commands blindly in production. An unused image may be required for rollback, and an unattached volume may contain important data.

### 8.5 Access a running container

```bash
docker exec -it web sh
```

If Bash is available:

```bash
docker exec -it web bash
```

Check running processes:

```bash
docker top web
```

Check application logs:

```bash
docker logs --tail 100 web
```

Check the container exit state:

```bash
docker inspect web --format '{{json .State}}'
```

### Chapter 9: Docker Compose

### 9.1 What is Docker Compose?

Docker Compose defines and manages multi-container applications using a YAML file.

Instead of manually creating containers, networks and volumes, you can define everything in one configuration.

### 9.2 Practical Compose configuration

Save as `compose.yaml` alongside the Python application from Chapter 4.

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8000"
    restart: unless-stopped
    mem_limit: 512m
    cpus: 1.0
    networks:
      - app-network
    depends_on:
      redis:
        condition: service_healthy

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  redis-data:
```

This demonstrates application dependencies and internal networking. The sample FastAPI application would need additional Redis client code to actually use Redis.

Deploy:

```bash
docker compose up -d --build
```

Verify:

```bash
docker compose ps
docker compose logs -f
docker compose exec redis redis-cli ping
```

Expected Redis response:

```text
PONG
```

### 9.3 Important Compose commands

| Command                      | Purpose                                              |
| ---------------------------- | ---------------------------------------------------- |
| docker compose up -d         | Start application stack                              |
| docker compose down          | Remove stack containers and default project networks |
| docker compose stop          | Stop services                                        |
| docker compose start         | Start existing services                              |
| docker compose restart       | Restart services                                     |
| docker compose ps            | List services                                        |
| docker compose logs          | View logs                                            |
| docker compose build         | Build images                                         |
| docker compose pull          | Pull images                                          |
| docker compose config        | Validate and resolve configuration                   |
| docker compose up -d --build | Rebuild and update services                          |
| docker compose down -v       | Remove stack and associated non-external volumes     |

The modern Compose command is `docker compose`. The older `docker-compose` V1 implementation is legacy.

Important: Basic `depends_on` controls startup order, not application readiness. Health conditions can be used to wait for a dependency to become healthy. Docker Docs +1

### Chapter 10: Advanced Docker concepts

### 10.1 Restart policies

| Policy         | Behaviour                                           |
| -------------- | --------------------------------------------------- |
| no             | No automatic restart; default                       |
| on-failure     | Restart after non-zero exit                         |
| on-failure:5   | Maximum five restart attempts per failure sequence  |
| always         | Restart after exit, subject to manual-stop behavior |
| unless-stopped | Restart unless explicitly stopped                   |

```bash
docker run -d --name web --restart unless-stopped nginx:alpine
```

Update an existing container:

```bash
docker update --restart unless-stopped web
```

A restart policy reacts to container termination. A standalone Docker container becoming unhealthy does not automatically trigger a restart merely because its health status changed. Docker Docs +1

### 10.2 Container health checks

Possible health states:

* Starting

* Healthy

* Unhealthy

```bash
docker inspect web --format '{{json .State.Health}}'
```

A running container is not necessarily a healthy application.

For example, Nginx may be running successfully while its upstream application is unavailable.

### 10.3 CPU and memory limits

### Container resource configuration

CPU quota

1 CPUs

Memory limit

512 MB

docker run -d --name app --cpus=1 --memory=512m nginx:alpine

 Copy commandThese are resource limits, not dedicated resource reservations or live utilization measurements.

By default, standalone Docker containers do not have explicit CPU and memory limits. Docker Docs

Update running container limits:

```bash
docker update --memory 1g --cpus 2 app
```

### 10.4 Important exit codes

| Exit code | Common meaning                                 |
| --------- | ---------------------------------------------- |
| 0         | Successful process termination                 |
| 1         | General application failure                    |
| 2         | Application-dependent usage or execution error |
| 125       | Docker failed to run container                 |
| 126       | Command could not be invoked                   |
| 127       | Command not found                              |
| 137       | Process terminated by SIGKILL                  |
| 139       | Segmentation fault                             |
| 143       | Process terminated by SIGTERM                  |

Exit code 137 can indicate an OOM kill, but it does not prove that an OOM occurred.

Check:

```bash
docker inspect app --format '{{.State.OOMKilled}}'
```

### 10.5 Other advanced concepts

| Concept              | Explanation                                                   |
| -------------------- | ------------------------------------------------------------- |
| PID 1                | Primary container process                                     |
| Init process         | Helps forward signals and reap child processes                |
| OCI                  | Standard container image and runtime specifications           |
| Rootless Docker      | Run Docker daemon and containers without host root privileges |
| Docker context       | Manage connections to different Docker engines                |
| Docker Swarm         | Docker's native multi-host orchestration                      |
| Docker-in-Docker     | Run a Docker daemon inside a container                        |
| Socket mounting      | Access host Docker API from a container                       |
| Live restore         | Reduce downtime during supported daemon interruptions         |
| CPU throttling       | Restriction when container reaches CPU quota                  |
| OOM killer           | Terminates processes under memory constraints                 |
| Container checkpoint | Experimental/configuration-dependent process state capture    |
| SBOM                 | Inventory of software packages and dependencies               |
| Image signing        | Verify artifact publisher and integrity                       |
| Image provenance     | Records information about how artifacts were built            |

### Chapter 11: Docker production environment

### 11.1 Enterprise AWS architecture

Example multi-AZ container deployment. An orchestrator such as ECS or Kubernetes manages replicas and recovery.

### 11.2 Production CI/CD flow

Developer pushes code to Git

Jenkins / GitHub Actions pipeline

Unit tests and code quality checks

Docker image build

Trivy vulnerability scanning

Push immutable image to ECR

Deploy using ECS / Kubernetes / Argo CD

Health checks and smoke tests

Monitoring and alerting

### 11.3 Deployment strategies

| Strategy   | Description                                                  |
| ---------- | ------------------------------------------------------------ |
| Recreate   | Stop old version and deploy new version                      |
| Rolling    | Replace instances gradually                                  |
| Blue-green | Maintain old and new environments, then switch traffic       |
| Canary     | Send a small percentage of traffic to new version            |
| Immutable  | Replace containers instead of modifying running applications |

Standalone Docker does not automatically provide rolling updates or multi-host scheduling. These require an orchestrator or additional deployment automation.

### 11.4 Rollback strategy

Suppose application version `v2` is failing.

Check logs:

```bash
docker logs --tail 100 app
```

Deploy previous image:

```bash
docker pull yourusername/app:v1
```

For a simple standalone test environment:

```bash
docker stop app
docker rm app
docker run -d --name app -p 8080:8000 yourusername/app:v1
```

In production, restore the previous configuration, environment variables, mounts, networks and resource limits as well. Use orchestrator-managed rollback or blue-green traffic switching to minimize downtime.

### 11.5 High availability and disaster recovery

| Requirement                 | Solution                                      |
| --------------------------- | --------------------------------------------- |
| Container process failure   | Restart policies or orchestrator              |
| EC2 host failure            | Multiple hosts and automatic rescheduling     |
| Availability Zone failure   | Multi-AZ deployment                           |
| Application version failure | Rollback to known-good image                  |
| Registry failure            | Replication or approved backup registry       |
| Volume failure              | Storage backups and tested restore procedures |
| Database failure            | Managed database HA and backups               |
| Traffic overload            | Load balancing and autoscaling                |

### Chapter 12: Docker security

### 12.1 Security layers

Source code

Secret scanning and dependency checks

Build process

Trusted base images and secure BuildKit secrets

Container image

Vulnerability scanning, SBOM and signing

Registry

Authentication, access control and encryption

Container runtime

Non-root user, capabilities, seccomp and limits

Network

Restricted ports and network segmentation

Host

Kernel patching, access control and monitoring

### 12.2 Important security controls

| Control                   | Purpose                                      |
| ------------------------- | -------------------------------------------- |
| Non-root user             | Reduce application privileges                |
| Rootless mode             | Reduce daemon and runtime privilege exposure |
| Linux capabilities        | Restrict privileged kernel operations        |
| Seccomp                   | Restrict system calls                        |
| AppArmor/SELinux          | Enforce additional security policies         |
| Read-only root filesystem | Restrict filesystem modifications            |
| Resource limits           | Reduce resource exhaustion risk              |
| Image scanning            | Identify known vulnerabilities               |
| Network isolation         | Restrict communication                       |
| Secrets management        | Protect credentials                          |
| TLS                       | Encrypt remote API and registry connections  |

### 12.3 Hardened container example

For the FastAPI image built earlier:

```bash
docker run -d \
  --name secure-app \
  --user 10001:10001 \
  --read-only \
  --tmpfs /tmp \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  --memory 512m \
  --cpus 1 \
  -p 127.0.0.1:8080:8000 \
  python-app:v1
```

Validate application compatibility before applying restrictive security settings in production.

### 12.4 Image vulnerability scanning

Using an installed Trivy CLI:

```bash
trivy image python-app:v1
```

Fail the build when high or critical vulnerabilities are detected:

```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 python-app:v1
```

Scan results must be evaluated against the organization's vulnerability management policies.

### 12.5 Secret management

Never include actual API keys in Dockerfiles.

Avoid:

```dockerfile
ENV API_KEY=your-secret-key
```

Use runtime secret injection, mounted secret files, AWS Secrets Manager or another approved secrets manager.

For build-time credentials, use BuildKit secret mounts rather than `ARG` or `ENV`. Docker Docs +1

Security warning: Mounting `/var/run/docker.sock` into a container can provide powerful control over the Docker host. Do not give untrusted containers access to it.

### Chapter 13: Monitoring and observability

### 13.1 Monitoring architecture

### 13.2 Important metrics

| Metric                   | Why monitor it?                  |
| ------------------------ | -------------------------------- |
| Container CPU usage      | Detect high processing load      |
| CPU throttling           | Detect restrictive CPU quotas    |
| Memory usage             | Identify memory growth           |
| Memory limit utilization | Predict OOM risk                 |
| Container restarts       | Identify application instability |
| Container health         | Detect application failures      |
| Disk usage               | Avoid storage exhaustion         |
| Network receive/transmit | Identify traffic patterns        |
| Request latency          | Detect application slowdown      |
| HTTP 5xx errors          | Identify server-side failures    |
| Request rate             | Identify workload changes        |

### 13.3 Docker stats dashboard example

Illustrative monitoring snapshot — not live container data

Running containers

### 4

Unhealthy containers

### 1

frontend

CPU

25%

RAM

35%

backend

CPU

87%

RAM

92%

redis

CPU

12%

RAM

40%

worker

CPU

45%

RAM

62%

In this example, the backend requires investigation because its CPU and memory usage are considerably higher than the other containers.

Check:

```bash
docker stats --no-stream
docker top backend
docker logs --since 10m backend
docker inspect backend
```

### 13.4 Prometheus queries

Container CPU consumption in CPU cores:

```promql
sum by (name) (
  rate(container_cpu_usage_seconds_total{image!=""}[5m])
)
```

Container working-set memory in MB:

```promql
container_memory_working_set_bytes{image!=""}
/ 1024 / 1024
```

CPU throttling percentage:

```promql
100 *
rate(container_cpu_cfs_throttled_periods_total[5m])
/
rate(container_cpu_cfs_periods_total[5m])
```

Metric and label availability depends on the exporter, runtime and configuration.

### Chapter 14: 20 production troubleshooting incidents

Always follow this sequence:

1

Detect the alert

2

Understand business impact

3

Check recent changes

4

Investigate logs and metrics

5

Identify root cause

6

Apply safest possible fix

7

Verify application recovery

8

Document and prevent recurrence

The following incidents are realistic training scenarios. Alerts and outputs are illustrative.

### Incident 1: Container is running but application is inaccessible

Severity: P1/P2 Alert: Application endpoint unavailable.

Check:

```bash
docker ps
docker port web
docker logs --tail 100 web
docker exec web wget -qO- http://127.0.0.1:80
```

Possible root causes:

* Incorrect port mapping.

* Application listening on wrong port.

* Host firewall or AWS security group blocking traffic.

* Application listening only on container localhost.

Fix the port mapping or application binding and recreate the container if needed.

Verify:

```bash
curl http://localhost:8080
```

Healthy result: HTTP 200. Unhealthy result: connection refused or timeout.

Prevention: application health checks and deployment smoke tests.

### Incident 2: Container keeps restarting

Severity: P2 Alert: Container restart frequency above threshold.

```bash
docker ps -a
docker logs --tail 100 app
docker inspect app --format '{{json .State}}'
docker inspect app --format '{{.RestartCount}}'
```

Possible causes: application crash, missing environment variables, failed dependencies or incorrect startup command.

Fix the application configuration or roll back to a known-good image.

Verify stable container uptime and no new restart events.

### Incident 3: Container OOMKilled

Severity: P2 Alert: Container memory utilization above 95%.

```bash
docker stats --no-stream
docker inspect app --format '{{.State.OOMKilled}}'
docker inspect app --format '{{.HostConfig.Memory}}'
```

Unhealthy result: `OOMKilled=true`, potentially exit code 137.

Investigate memory leaks and workload changes. Increase memory only when justified and host capacity is available.

Verify stable memory consumption and successful requests.

### Incident 4: High CPU usage

Severity: P2 Alert: Container CPU utilization elevated.

```bash
docker stats --no-stream
docker top app
docker logs --since 10m app
```

Investigate traffic spikes, infinite loops, expensive database queries and CPU throttling.

Optimize the application, scale replicas or adjust resource limits where appropriate.

Verify CPU, throttling and application latency.

### Incident 5: Docker host disk full

Severity: P1/P2 Alert: Filesystem usage above 95%.

```bash
df -h
df -i
docker system df -v
sudo du -sh /var/lib/docker /var/lib/containerd
```

Possible causes: accumulated images, build cache, large container logs and persistent data.

Remove confirmed unused resources, configure log rotation or expand storage.

Verify available disk space and application write operations.

### Incident 6: Docker daemon unavailable

```bash
sudo systemctl status docker
sudo journalctl -u docker -n 100 --no-pager
docker version
docker context ls
```

Unhealthy message:

```text
Cannot connect to the Docker daemon
```

Check daemon status, invalid configuration, permissions and selected Docker context.

On Windows, confirm Docker Desktop is running.

Verify that `docker version` returns both client and server information.

### Incident 7: Image pull failure

```bash
docker pull nginx:alpine
docker info
```

Investigate registry connectivity, DNS, proxy configuration, authentication and image tags.

Possible errors include `unauthorized`, `manifest unknown` and network timeouts.

Fix the exact cause and retry the pull.

Prevention: approved registries, controlled image versions and registry monitoring.

### Incident 8: Port already allocated

```bash
docker ps
docker port web
```

Linux:

```bash
sudo ss -lntp
```

Windows PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 8080
```

Unhealthy result: port binding fails because an existing process uses the port.

Assign an unused host port or remove the conflict after verifying ownership.

### Incident 9: Container DNS resolution failure

```bash
docker network inspect app-network
docker exec frontend cat /etc/resolv.conf
docker exec frontend nslookup backend
```

Possible causes: containers are on different networks, wrong service name or upstream DNS failure.

Attach the correct network or fix DNS configuration.

Verify successful name resolution and HTTP connectivity.

### Incident 10: Container cannot connect to database

```bash
docker logs --tail 100 app
docker network ls
docker inspect app
```

Check database availability, hostname, port, authentication, TLS, network rules and connection pool exhaustion.

Fix the failed dependency.

Verify application database operations and recovery of the error rate.

### Incident 11: Data lost after container recreation

```bash
docker inspect app --format '{{json .Mounts}}'
docker volume ls
```

Possible cause: application stored data in the container writable layer instead of a persistent mount.

Restore from available backup or surviving volume.

Prevention: named volumes or external persistent storage, plus tested backups.

### Incident 12: Permission denied inside container

```bash
docker exec app id
docker exec app ls -ld /app
docker inspect app --format '{{json .Mounts}}'
```

Investigate UID/GID mismatch, read-only mounts, SELinux policies or file ownership.

Correct permissions using least privilege. Avoid `chmod 777` as a generic solution.

### Incident 13: Image build taking 40 minutes

```bash
docker build --progress=plain -t app:test .
docker image history app:test
docker system df
```

Investigate dependency downloads, cache invalidation, large build contexts and unnecessary compilation.

Optimize Dockerfile instruction ordering, use `.dockerignore`, BuildKit caching and multi-stage builds.

Verify build duration under comparable conditions.

### Incident 14: Docker image too large

```bash
docker images
docker image history app:v1
```

Possible causes: full OS image, unnecessary build tools, package caches and copied source artifacts.

Use smaller supported base images and multi-stage builds.

Verify reduced image size without breaking functionality.

### Incident 15: Container unhealthy but still running

```bash
docker inspect app --format '{{json .State.Health}}'
docker logs --tail 100 app
```

Check health endpoint, startup time, timeout, dependency availability and health-check command.

Fix the application or incorrect probe.

Remember: standalone Docker does not automatically restart an unhealthy container solely because of its health status.

### Incident 16: Nginx returning HTTP 502

```bash
docker logs --tail 100 nginx
docker network inspect app-network
docker exec nginx wget -qO- http://backend:8000/health
```

Possible causes: backend unavailable, wrong upstream port, DNS failure or invalid Nginx configuration.

Restore backend health and correct upstream configuration.

Verify successful requests through Nginx, not only directly to backend.

### Incident 17: Container stopped after host reboot

```bash
docker ps -a
docker inspect app --format '{{json .HostConfig.RestartPolicy}}'
sudo systemctl status docker
```

Check Docker service startup, restart policy and dependency availability.

Enable approved startup and recovery configuration.

Verify restart behavior in a controlled environment.

### Incident 18: Wrong CPU architecture

Common error:

```text
exec format error
```

Check:

```bash
docker image inspect app:v1 --format '{{.Os}}/{{.Architecture}}'
docker info
```

An architecture mismatch is one possible cause; malformed executables or startup scripts can also cause this error.

Build for the correct target platform and verify application startup.

### Incident 19: Docker registry push rejected

```bash
docker image ls
docker login
docker push yourusername/app:v1
```

Check repository name, token expiry, write permissions and immutable-tag policies.

Use the correct registry credentials and approved release tag.

Verify the pushed image digest.

### Incident 20: Application fails after deployment

```bash
docker ps -a
docker logs --since 15m app
docker inspect app
docker image ls
```

Compare previous and current image versions, application configuration, dependencies and deployment changes.

Roll back if customer impact is significant and the previous version is known to be safe.

Verify HTTP success rate, latency, resource consumption and application functionality.

### Chapter 15: 10 hands-on Docker labs

### Docker practical training tracker

Complete each lab on Docker Desktop.

### 0/10

Lab 1: Run your first container

Deploy Nginx and understand port publishingView lab commands

Lab 2: Container lifecycle

Create, stop, start and inspect a containerView lab commands

Lab 3: Build a custom Python image

Use the Chapter 4 application filesView lab commands

Lab 4: Container networking

Create a custom bridge and test DNSView lab commands

Lab 5: Persistent storage

Verify data survives container removalView lab commands

Lab 6: Docker Compose

Deploy Chapter 9 application stackView lab commands

Lab 7: Resource limits

Understand CPU and memory restrictionsView lab commands

Lab 8: Application crash

Reproduce a non-zero exit and inspect itView lab commands

Lab 9: Container health checks

Inspect health-check success and failureView lab commands

Lab 10: Image backup and recovery

Save an image and load the archiveView lab commands

Expected lab results:

| Lab | Successful result                               |
| --- | ----------------------------------------------- |
| 1   | Nginx page accessible                           |
| 2   | Container state is running                      |
| 3   | FastAPI health endpoint returns healthy         |
| 4   | Container name resolves and HTTP works          |
| 5   | Stored file remains after container removal     |
| 6   | Compose services start and Redis returns PONG   |
| 7   | Configured CPU and memory limits visible        |
| 8   | Container exit code is 1                        |
| 9   | Container becomes unhealthy after failed checks |
| 10  | Image archive loads successfully                |

Use a dedicated lab environment. Ensure container names and host ports are not already occupied.

### Chapter 16: Integration with other DevOps tools

### 16.1 Docker and Kubernetes

Dockerfile

Docker / BuildKit image build

Container registry — ECR / Docker Hub

Kubernetes Deployment

Kubelet

CRI-compatible runtime — containerd / CRI-O

Running application container

Kubernetes does not need Docker Engine to run Docker-built OCI-compatible images. Kubernetes commonly uses containerd or CRI-O through the Container Runtime Interface.

Deploy your local Docker image into your Kind cluster:

```bash
kind load docker-image python-app:v1 --name devops-cluster
```

Deployment YAML:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: python-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: python-app
  template:
    metadata:
      labels:
        app: python-app
    spec:
      containers:
        - name: app
          image: python-app:v1
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8000
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
```

Deploy and verify:

```bash
kubectl apply -f deployment.yaml
kubectl get pods
kubectl rollout status deployment/python-app
kubectl port-forward deployment/python-app 9090:8000
```

Access:

```text
http://localhost:9090/health
```

### 16.2 Docker and AWS ECR

Local Docker / Jenkins

Build → Tag → Authenticate → Push

Amazon ECR

AWS ECS

AWS EKS

Amazon EC2

PowerShell example using AWS CLI credentials with appropriate ECR permissions:

```powershell
$account = aws sts get-caller-identity --query Account --output text
$region = "ap-south-1"
$registry = "$account.dkr.ecr.$region.amazonaws.com"

aws ecr get-login-password --region $region | docker login --username AWS --password-stdin $registry

docker tag python-app:v1 "$registry/python-app:v1"

docker push "$registry/python-app:v1"
```

The ECR repository `python-app` must already exist.

### 16.3 Docker and Jenkins

Example Jenkins pipeline for a Linux agent with Docker and Trivy installed:

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'python-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                trivy image \
                  --severity HIGH,CRITICAL \
                  --exit-code 1 \
                  $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                docker run --rm \
                  --entrypoint python \
                  $IMAGE_NAME:$IMAGE_TAG \
                  -c "import app"
                '''
            }
        }
    }
}
```

This pipeline builds, scans and performs a basic import smoke test. A full production pipeline should additionally run automated application tests, push to an authenticated registry and deploy using approved release controls.

### 16.4 Other integrations

| Tool                     | Docker integration                                            |
| ------------------------ | ------------------------------------------------------------- |
| Terraform                | Provision container infrastructure, registries and networking |
| GitHub Actions           | Build, scan and publish images                                |
| GitLab CI/CD             | Containerized builds and registry integration                 |
| Argo CD                  | Deploy Kubernetes manifests referencing container images      |
| Azure ACR                | Store and distribute container images                         |
| Azure AKS                | Run containerized workloads                                   |
| Google Artifact Registry | Store container images                                        |
| Google GKE               | Run Kubernetes workloads                                      |
| OpenShift                | Run OCI container images using CRI-O                          |
| Prometheus               | Collect container and application metrics                     |
| Grafana                  | Visualize metrics                                             |
| Splunk                   | Centralized container logs                                    |
| AWS CloudWatch           | Container logs, metrics and alerts                            |

### Chapter 17: Docker interview preparation

### 17.1 Thirty fundamental interview questions

1. What is Docker?

Docker packages applications and their dependencies into container images. It provides consistent deployment environments and reduces dependency conflicts.

2. What is a container?

A container is an isolated instance of an image that runs application processes using the underlying operating system kernel.

3. What is an image?

An image is a read-only application template containing application files, dependencies and runtime configuration.

4. Docker vs virtual machine?

Containers share an operating system kernel, while VMs normally run separate guest operating systems. Containers usually have lower resource overhead.

5. What is Docker Engine?

It is the container management platform consisting of the Docker daemon, API and client tooling.

6. What is dockerd?

It is the Docker daemon that manages images, containers, networks and volumes.

7. What is Docker Hub?

It is a hosted container image registry where images can be published and downloaded.

8. What is Dockerfile?

A Dockerfile defines instructions to build a container image in a repeatable manner.

9. What is Docker Compose?

Compose defines and manages multi-container applications using a YAML configuration.

10. What is a volume?

A volume provides persistent storage managed independently of a container's lifecycle.

11. What is a bind mount?

A bind mount makes a specific host filesystem path available inside a container.

12. What is docker run?

It creates and starts a new container from an image.

13. What is docker start?

It starts an existing stopped or created container.

14. What is docker exec?

It executes an additional command inside an already running container.

15. What is docker attach?

It attaches to the primary process's configured input and output streams.

16. What is docker pull?

It downloads an image from a container registry.

17. What is docker push?

It publishes an image to a container registry.

18. What is docker build?

It builds an image using a Dockerfile and build context.

19. What is docker inspect?

It provides detailed JSON metadata about Docker objects.

20. What is docker logs?

It retrieves container logs supported by the configured logging mechanism.

21. What is docker stats?

It displays container resource usage, including CPU and memory.

22. What is EXPOSE?

It documents the intended listening port but does not publish it on the host.

23. What is port mapping?

It forwards traffic from a host port to a specified container port.

24. What is a Docker network?

It provides network connectivity and isolation between containers and external systems.

25. What is bridge networking?

It connects containers through a virtual bridge on the same Docker host.

26. What is host networking?

It allows a container to share the host network environment instead of normal isolated networking.

27. What is the latest tag?

It is a conventional default tag, not a guarantee that an image is the newest available release.

28. What is an image layer?

It is a reusable filesystem change set forming part of a container image.

29. What is docker stop?

It sends a configured stop signal and waits before forcefully terminating the container if required.

30. What is docker kill?

It sends a signal to the container's primary process, using SIGKILL by default.

### 17.2 Thirty advanced interview questions

| Question                              | Answer                                                                           |
| ------------------------------------- | -------------------------------------------------------------------------------- |
| 1. What are namespaces?               | Kernel mechanisms that isolate resource visibility.                              |
| 2. What are cgroups?                  | Kernel mechanisms for resource accounting and control.                           |
| 3. What is containerd?                | Container runtime manager handling execution and lifecycle.                      |
| 4. What is runc?                      | OCI runtime that creates and starts container processes.                         |
| 5. What is containerd-shim?           | Supervises container execution independently of higher-level runtime services.   |
| 6. What is OCI?                       | Standard specifications for container images and runtimes.                       |
| 7. What is OverlayFS?                 | A layered filesystem that combines lower and upper directories.                  |
| 8. What is copy-on-write?             | Filesystem changes are written separately without modifying shared image layers. |
| 9. What is a multi-stage build?       | Uses separate build and runtime stages to reduce final image contents.           |
| 10. What is BuildKit?                 | Modern container image build engine.                                             |
| 11. What is Buildx?                   | Extended CLI interface to BuildKit capabilities.                                 |
| 12. What is build context?            | Files and resources made available to the image builder.                         |
| 13. What is .dockerignore?            | Excludes unnecessary files from the build context.                               |
| 14. What is rootless Docker?          | Runs Docker daemon and containers without host root privileges.                  |
| 15. What is seccomp?                  | Restricts system calls available to processes.                                   |
| 16. What are capabilities?            | Fine-grained Linux privileges.                                                   |
| 17. What is Docker live restore?      | Helps maintain containers during supported daemon interruptions.                 |
| 18. What is Docker Swarm?             | Native Docker multi-host orchestration.                                          |
| 19. What is overlay networking?       | Virtual networking connecting containers across hosts.                           |
| 20. What is macvlan?                  | Network driver giving containers distinct MAC addresses.                         |
| 21. What is embedded DNS?             | Docker-managed service name resolution on user-defined networks.                 |
| 22. What is image digest?             | Content-based identifier for a specific image manifest or index.                 |
| 23. What is image manifest?           | Metadata describing image configuration and layers.                              |
| 24. What is multi-architecture image? | An image index referencing builds for different platforms.                       |
| 25. What is an SBOM?                  | Inventory of software components inside an artifact.                             |
| 26. What is image signing?            | Cryptographic verification of artifact identity and integrity.                   |
| 27. What is CPU throttling?           | Restricting execution when CPU quota is exhausted.                               |
| 28. What is PID 1?                    | Primary process inside the container's PID namespace.                            |
| 29. What is Docker context?           | Configuration for connecting to a selected Docker endpoint.                      |
| 30. What is Docker-in-Docker?         | Running a Docker daemon within a container.                                      |

### 17.3 Thirty scenario-based interview questions

| Interview scenario                                | Expected approach                                                 |
| ------------------------------------------------- | ----------------------------------------------------------------- |
| 1. Container is running but inaccessible          | Check port mapping, application listener, firewall and network.   |
| 2. Container exits immediately                    | Check startup command, exit code and logs.                        |
| 3. Container repeatedly restarts                  | Check restart count, application errors and dependencies.         |
| 4. Container consumes excessive memory            | Inspect stats, limits and memory leaks.                           |
| 5. CPU reaches 100%                               | Investigate processes, workload and CPU throttling.               |
| 6. Disk becomes full                              | Inspect images, logs, volumes and build cache.                    |
| 7. Image build is slow                            | Optimize build context and caching.                               |
| 8. Image size is 5 GB                             | Use multi-stage build and remove unnecessary dependencies.        |
| 9. Image pull fails                               | Check registry, authentication, DNS and network.                  |
| 10. Image push fails                              | Check registry permissions and repository configuration.          |
| 11. Container cannot resolve DNS                  | Check network membership and DNS configuration.                   |
| 12. Application returns 502                       | Check upstream service and proxy configuration.                   |
| 13. Container cannot access Internet              | Check routing, DNS, NAT and proxy settings.                       |
| 14. Database loses data                           | Check persistent volume and backup availability.                  |
| 15. Need to change container port mapping         | Recreate container with updated mapping.                          |
| 16. Need to increase container memory             | Use docker update where appropriate.                              |
| 17. Need zero-downtime deployment                 | Use load-balanced replicas and rolling/blue-green deployment.     |
| 18. Need to deploy older release                  | Roll back to known-good image and configuration.                  |
| 19. Host reboot stops application                 | Check restart policy and Docker service startup.                  |
| 20. Container becomes unhealthy                   | Inspect health-check output and application dependencies.         |
| 21. Need to protect credentials                   | Use secret manager or mounted secret files.                       |
| 22. Critical image vulnerability detected         | Assess impact, patch image, scan and redeploy.                    |
| 23. Need to access a running container            | Use docker exec with an available shell.                          |
| 24. Image runs on Windows laptop but fails on ARM | Check architecture and build correct platform image.              |
| 25. Need container-to-container communication     | Use user-defined network and service names.                       |
| 26. Need to backup container data                 | Use application-consistent volume or database backup.             |
| 27. Need to run container without root            | Configure USER and appropriate permissions.                       |
| 28. Jenkins cannot connect to Docker              | Check agent environment, daemon endpoint and authorization.       |
| 29. Need to move image between offline hosts      | Use docker save and docker load.                                  |
| 30. Container host fails                          | Use multi-host orchestration and automatic workload rescheduling. |

### 17.4 Twenty troubleshooting interview questions

| Question                                   | First investigation                                |
| ------------------------------------------ | -------------------------------------------------- |
| How do you check container logs?           | docker logs --tail 100 app                         |
| How do you check CPU usage?                | docker stats --no-stream                           |
| How do you check exit code?                | docker inspect app --format '{{.State.ExitCode}}'  |
| How do you confirm OOMKilled?              | docker inspect app --format '{{.State.OOMKilled}}' |
| How do you check container restart count?  | Inspect .RestartCount                              |
| How do you check port mapping?             | docker port app                                    |
| How do you check container IP?             | Inspect .NetworkSettings.Networks                  |
| How do you check networks?                 | docker network inspect NETWORK                     |
| How do you check disk usage?               | docker system df -v                                |
| How do you check running processes?        | docker top app                                     |
| How do you verify health status?           | Inspect .State.Health                              |
| How do you check volume mounts?            | Inspect .Mounts                                    |
| How do you check image creation date?      | Inspect image .Created                             |
| How do you check Docker version?           | docker version                                     |
| How do you check daemon logs?              | journalctl -u docker on systemd Linux              |
| How do you check Docker events?            | docker events                                      |
| How do you check build layers?             | docker image history IMAGE                         |
| How do you check restart policy?           | Inspect .HostConfig.RestartPolicy                  |
| How do you check CPU and memory limits?    | Inspect .HostConfig                                |
| How do you validate Compose configuration? | docker compose config                              |

### 17.5 Tricky interview questions

Can one image create multiple containers?

Yes. Multiple containers can share the same read-only image layers, with separate runtime configuration and writable layers.

Can a container run without a full operating system?

Yes. The container requires its application dependencies and compatible kernel functionality, not a complete guest operating system.

Can two containers use port 80 simultaneously?

Yes. They can listen on port 80 inside separate network namespaces. However, they cannot publish the same host IP, port and protocol combination simultaneously.

Does restarting a container delete its data?

No. Restarting normally preserves the writable layer. Removing and recreating the container can lose data stored only in that layer.

Does Kubernetes require Docker?

No. Kubernetes uses CRI-compatible runtimes such as containerd and CRI-O. Docker can still be used to build the container images.

### Chapter 18: Docker comparison and best practices

### 18.1 Docker vs other technologies

| Technology     | Main responsibility                                         |
| -------------- | ----------------------------------------------------------- |
| Docker         | Build and run containers                                    |
| Podman         | Container and image management with daemonless architecture |
| containerd     | Container runtime management                                |
| CRI-O          | Kubernetes-focused container runtime                        |
| Kubernetes     | Container orchestration                                     |
| OpenShift      | Enterprise Kubernetes platform                              |
| Docker Compose | Multi-container application management                      |
| Docker Swarm   | Multi-host container orchestration                          |
| AWS ECS        | AWS-managed container orchestration                         |
| AWS EKS        | AWS-managed Kubernetes                                      |

Docker and Kubernetes are complementary technologies, not direct replacements for each other.

### 18.2 Production readiness checklist

### Production readiness assessment

0/18

Application runs as a non-root user

Base image is trusted and supported

Image version or digest is controlled

Image vulnerability scanning is configured

Secrets are not stored in the image

CPU and memory limits are configured

Application health checks are configured

Persistent data is stored outside writable layer

Backup and restoration procedures are tested

Container logs are collected and rotated

Unnecessary ports are not published

Network access follows least privilege

Multiple hosts are used when HA is required

CI/CD includes tests and security scanning

Rollback procedure is documented and tested

Monitoring and alerts are configured

Graceful shutdown is supported

Docker host and kernel are regularly patched

### Chapter 19: Docker quick revision notes

### 19.1 Important terminology

| Term           | Remember                       |
| -------------- | ------------------------------ |
| Image          | Application template           |
| Container      | Running or created instance    |
| Registry       | Image storage and distribution |
| Dockerfile     | Build instructions             |
| BuildKit       | Image builder                  |
| Namespace      | Isolation                      |
| Cgroup         | Resource control               |
| Bridge         | Virtual network                |
| Volume         | Persistent storage             |
| Compose        | Multi-container configuration  |
| Swarm          | Orchestration                  |
| Digest         | Content-based image identity   |
| Health check   | Application health status      |
| Restart policy | Recovery after container exit  |

### 19.2 Important ports

| Port         | Typical purpose                             |
| ------------ | ------------------------------------------- |
| 80           | HTTP                                        |
| 443          | HTTPS                                       |
| 2375         | Docker remote API without TLS, when enabled |
| 2376         | Docker remote API over TLS, when configured |
| 2377         | Swarm management                            |
| 7946 TCP/UDP | Swarm node communication                    |
| 4789 UDP     | Swarm overlay networking                    |
| 5000         | Common self-hosted registry port            |
| 8000         | Common Python web application port          |
| 9090         | Prometheus default web port                 |
| 3000         | Grafana default web port                    |

Docker does not expose a remote TCP API by default on a typical native Linux installation. Never expose an unauthenticated Docker API to the Internet.

### 19.3 Frequently forgotten concepts

* Image `EXPOSE` does not publish ports.

* Container running status does not guarantee application health.

* Container IP addresses can change.

* Restart policy does not provide host-level HA.

* Restart policy alone does not recover an unhealthy but running container.

* Exit code 137 does not always mean OOMKilled.

* Volumes must be backed up separately from images.

* Docker Compose is not equivalent to Kubernetes.

* Tags can change; digests identify specific content.

* Docker Desktop Linux networking differs from native Linux Docker networking.

### Chapter 20: Docker learning roadmap

Based on your existing Kubernetes, AWS, Jenkins and production support experience, focus more on Docker internals, networking and troubleshooting rather than spending too much time on basic commands.

Day 1–2

Docker fundamentals

Images, containers, lifecycle, commands and architecture

Day 3–4

Dockerfile and image optimization

BuildKit, caching, multi-stage builds and image layers

Day 5–6

Docker networking

Bridge, DNS, NAT, port mapping and traffic flow

Day 7

Persistent storage

Volumes, bind mounts, storage drivers and backups

Day 8

Docker Compose

Multi-container deployment and dependency management

Day 9–10

Advanced concepts and security

Namespaces, cgroups, capabilities, rootless mode and scanning

Day 11–12

Production troubleshooting

OOM, CPU, disk, network, DNS, crashes and deployment failures

Day 13

DevOps integration

Jenkins, ECR, Kubernetes, Kind and monitoring

Day 14

Interview and practical assessment

Scenario-based questions and end-to-end troubleshooting

### Official study resources

| Resource           | Documentation            |
| ------------------ | ------------------------ |
| Docker Engine      | Official documentation   |
| Docker CLI         | Command reference        |
| Dockerfile         | Dockerfile reference     |
| Networking         | Networking documentation |
| Storage            | Storage documentation    |
| Docker Compose     | Compose documentation    |
| Security           | Security documentation   |
| Build optimization | Build best practices     |

Scope note: This handbook covers all major requested Docker study areas, including 20 incidents, 10 labs and 110 interview questions. To keep it usable in chat, some command references, lab explanations and interview answers are concise rather than individually expanded into full lessons. Configuration examples are instructional and have not been executed against your laptop.

The five most important Docker areas for a DevOps engineer with 4–8 years of experience are architecture and internals, networking, image optimization, production troubleshooting, and CI/CD integration. You should be able to explain each area as well as demonstrate it practically.
