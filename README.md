# Task 4: Docker Deep Dive

## Introduction

In modern software development, applications are expected to run reliably across multiple environments such as development, testing, staging, and production. However, differences in operating systems, software versions, and system configurations often cause applications to behave inconsistently. Docker was introduced to solve this exact challenge by providing a standardized way to package and run applications.

This document provides a detailed and human-friendly explanation of Docker, covering its purpose, architecture, core concepts, and commonly used tools.

---

## 1. The Problem Docker Solves

Before Docker, developers commonly faced the issue known as **“It works on my machine.”** An application might run perfectly on a developer’s laptop but fail when deployed on another system due to missing dependencies, incompatible versions, or environment mismatches.

Docker solves these problems by:

* Packaging the application along with all its dependencies
* Ensuring consistency across all environments
* Reducing onboarding time for new developers
* Simplifying deployment and scaling

With Docker, the same container runs identically on a developer’s laptop, a test server, or a production cloud environment.

---

## 2. Virtual Machines vs Docker Containers

### Virtual Machines

Virtual Machines (VMs) virtualize physical hardware. Each VM includes a full operating system, required libraries, and the application itself. This makes VMs heavy and resource-intensive.

### Docker Containers

Docker containers virtualize the operating system instead of hardware. Containers share the host OS kernel and only include the application and its dependencies, making them lightweight and fast.

### Comparison Table

| Aspect         | Virtual Machines | Docker Containers     |
| -------------- | ---------------- | --------------------- |
| OS             | Full OS per VM   | Shared host OS kernel |
| Size           | Large (GBs)      | Small (MBs)           |
| Startup Time   | Minutes          | Seconds               |
| Resource Usage | High             | Low                   |
| Performance    | Slower           | Near-native           |

**Conclusion:** Docker containers are faster, lighter, and more efficient than virtual machines for most application use cases.

---

## 3. Understanding Docker Architecture

Docker uses a **client-server architecture** where different components work together to build, run, and manage containers.

### Components Installed with Docker

1. **Docker Client**

   * Command-line interface (CLI)
   * Used to interact with Docker using commands like `docker run`, `docker build`

2. **Docker Daemon (dockerd)**

   * Runs in the background
   * Responsible for building images, running containers, and managing networks and volumes

3. **Docker Images**

   * Read-only templates used to create containers
   * Built using Dockerfiles

4. **Docker Containers**

   * Running instances of Docker images
   * Isolated environments where applications execute

5. **Docker Registry**

   * Stores Docker images
   * Example: Docker Hub, private registries

---

## 4. Dockerfile Deep Dive

A Dockerfile is a text file containing instructions that Docker uses to build an image.

### Sample Dockerfile

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
EXPOSE 1337
CMD ["npm", "run", "start"]
```

### Explanation of Each Instruction

* **FROM**: Specifies the base image for the application
* **WORKDIR**: Sets the working directory inside the container
* **COPY**: Copies files from the host system to the container
* **RUN**: Executes commands during image build time
* **EXPOSE**: Declares the port on which the application runs
* **CMD**: Defines the default command to start the application

Dockerfiles make application builds repeatable and reliable.

---

## 5. Key Docker Commands

### Image Commands

```bash
docker build -t image-name .
docker images
docker rmi image-id
```

### Container Commands

```bash
docker run -p 3000:3000 image-name
docker ps
docker ps -a
docker stop container-id
docker rm container-id
```

### Debugging Commands

```bash
docker logs container-id
docker exec -it container-id sh
```

These commands are essential for daily Docker usage.

---

## 6. Docker Networking

Docker networking allows containers to communicate with each other and the outside world.

### Network Types

1. **Bridge Network** (Default)

   * Containers communicate using internal IPs

2. **Host Network**

   * Container shares the host’s network stack

3. **None Network**

   * Container has no network access

4. **Custom Bridge Network**

   * Allows containers to communicate using service names

Docker Compose commonly uses custom bridge networks.

---

## 7. Volumes and Data Persistence

By default, container data is lost when containers are removed. Docker volumes are used to persist data.

### Types of Storage

1. **Volumes**

   * Managed by Docker
   * Recommended for databases

2. **Bind Mounts**

   * Maps a host directory to a container directory

### Example

```bash
docker volume create app-data
docker run -v app-data:/var/lib/data image-name
```

Volumes ensure that important data remains safe across container restarts.

---

## 8. Docker Compose

Docker Compose is a tool for defining and running multi-container applications using a YAML file.

### Advantages

* Single command to start all services
* Easy service management
* Ideal for microservices

### Sample docker-compose.yml

```yaml
services:
  app:
    build: .
    ports:
      - "1337:1337"
    depends_on:
      - db

  db:
    image: postgres
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

### Common Commands

```bash
docker-compose up -d
docker-compose down
docker-compose logs
docker-compose build
```

---

## Conclusion

Docker has become a foundational tool in modern software development and DevOps. By containerizing applications, Docker ensures consistency, portability, scalability, and faster deployment cycles. Understanding Docker concepts such as images, containers, networking, volumes, and Docker Compose is essential for building reliable and production-ready applications.
