# 🐳 Docker Learning Guide - Hello Doc

A complete practical Docker learning project with a fullstack application!

## 📋 Table of Contents
1. [Prerequisites](#prerequisites)
2. [Project Structure](#project-structure)
3. [Docker Concepts](#docker-concepts)
4. [Step-by-Step Guide](#step-by-step-guide)
5. [Useful Docker Commands](#useful-docker-commands)
6. [What's Next](#whats-next)

---

## Prerequisites

### What You Need to Install

1. **Docker Desktop** - https://www.docker.com/products/docker-desktop/
   - Includes Docker CLI, Docker Daemon, and Docker Compose
   - Available for Windows, Mac, Linux

2. **Verify Installation**
   ```bash
   docker --version
   docker-compose --version
   ```

---

## Project Structure

```
hello_doc/
├── backend/
│   ├── Dockerfile          # Recipe to build backend image
│   ├── package.json        # Node.js dependencies
│   ├── server.js           # Express API server
│   └── .dockerignore       # Files to exclude from Docker image
├── frontend/
│   ├── Dockerfile          # Recipe to build frontend image
│   ├── index.html          # React/HTML frontend
│   └── nginx.conf          # Nginx web server config
├── docker-compose.yml      # Orchestrate multiple containers
└── README.md              # This file
```

---

## Docker Concepts

### 1. **Image**
Think of it like a **blueprint** or **template** for your application.
- Contains: Code, dependencies, runtime, configuration
- Lightweight, portable, immutable
- Example: `node:18-alpine` image

### 2. **Container**
Think of it like a **running instance** of an image.
- It's the actual running application
- Isolated from other containers
- Can be started, stopped, deleted
- Example: A running Node.js app from the `node:18-alpine` image

### 3. **Dockerfile**
A text file with instructions to build an image.
```dockerfile
FROM node:18-alpine       # Start from this base image
WORKDIR /app              # Set working directory
COPY . .                  # Copy files
RUN npm install           # Run commands
EXPOSE 5000               # Expose port
CMD ["node", "server.js"] # Default command
```

### 4. **docker-compose**
Tool to run **multiple containers** together as a single application.
- Define services (backend, frontend, database)
- Network between services
- Volume management
- Environment variables

---

## Step-by-Step Guide

### **Step 1: Build Individual Images**

#### Build Backend Image
```bash
cd backend
docker build -t hello-doc-backend .
```

What this does:
- Reads `Dockerfile`
- Executes each instruction
- Creates an image named `hello-doc-backend`
- `-t` = tag name

Check if image was created:
```bash
docker images | grep hello-doc-backend
```

#### Build Frontend Image
```bash
cd ../frontend
docker build -t hello-doc-frontend .
```

---

### **Step 2: Run Containers Individually (Optional)**

#### Run Backend Container
```bash
docker run -p 5000:5000 hello-doc-backend
```

Flags explained:
- `-p 5000:5000` = Map port 5000 (host) to 5000 (container)
- First 5000 = Your computer (host)
- Second 5000 = Inside container

Test it:
```bash
curl http://localhost:5000/api/hello
```

#### Run Frontend Container
In another terminal:
```bash
docker run -p 3000:80 hello-doc-frontend
```

Visit: http://localhost:3000

---

### **Step 3: Run Everything with Docker Compose (BEST WAY)**

From the root directory:

```bash
docker-compose up
```

This will:
1. Build both images (if not already built)
2. Create a network
3. Start both containers
4. Link them together

Output you'll see:
```
Creating network "hello_doc_default" with the default driver
Creating hello-doc-backend ... done
Creating hello-doc-frontend ... done
```

**Visit the app:**
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000/api/hello

---

### **Step 4: Useful Docker Compose Commands**

```bash
# Start services in foreground (see logs)
docker-compose up

# Start services in background
docker-compose up -d

# Stop services
docker-compose down

# View running containers
docker-compose ps

# View logs from all services
docker-compose logs

# View logs from specific service
docker-compose logs backend

# Follow logs in real-time
docker-compose logs -f frontend

# Execute command in running container
docker-compose exec backend npm list
```

---

## Useful Docker Commands

### **Image Commands**

```bash
# List all images
docker images

# Build an image
docker build -t my-app .

# Remove an image
docker rmi my-app

# Tag an image
docker tag my-app:latest my-app:v1.0

# Push to registry (after tagging)
docker push myregistry/my-app
```

### **Container Commands**

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Run a container
docker run -p 5000:5000 my-app

# Run container in background
docker run -d -p 5000:5000 my-app

# Stop a container
docker stop container_id

# Start a stopped container
docker start container_id

# Remove a container
docker rm container_id

# View container logs
docker logs container_id

# Execute command in running container
docker exec -it container_id bash

# View container details
docker inspect container_id
```

### **Volume Commands** (Persist Data)

```bash
# Create a volume
docker volume create my-volume

# List volumes
docker volume ls

# Run container with volume
docker run -v my-volume:/data my-app

# Host path mounting
docker run -v /home/user/data:/data my-app
```

### **Network Commands**

```bash
# List networks
docker network ls

# Create a network
docker network create my-network

# Run container on network
docker run --network my-network my-app

# Containers on same network can talk by container name
```

---

## What's Next? - Learning Path

### Level 1: Basics (You are here!) ✅
- ✅ Build images from Dockerfile
- ✅ Run containers
- ✅ Use docker-compose

### Level 2: Intermediate
- [ ] Create multi-stage builds
- [ ] Optimize image size
- [ ] Use environment variables
- [ ] Add database (PostgreSQL/MongoDB)
- [ ] Health checks
- [ ] Container networking

### Level 3: Advanced
- [ ] Docker Swarm or Kubernetes
- [ ] CI/CD pipelines (GitHub Actions)
- [ ] Private registries
- [ ] Docker secrets
- [ ] Production deployments

---

## 🎯 Practice Exercises

### Exercise 1: Modify Backend
1. Add a new API endpoint `/api/time` that returns current time
2. Rebuild the image: `docker build -t hello-doc-backend .`
3. Run with compose: `docker-compose up`
4. Test the new endpoint

### Exercise 2: Add Environment Variable
1. Edit `docker-compose.yml`
2. Add `PORT: 8000` to backend environment
3. Modify `server.js` to use `process.env.PORT`
4. Run: `docker-compose up`

### Exercise 3: Add Database
1. Uncomment PostgreSQL in `docker-compose.yml`
2. Connect backend to database
3. Create migrations
4. Run: `docker-compose up`

### Exercise 4: Push to Docker Hub
1. Create account at docker.com
2. Build image: `docker build -t yourusername/hello-doc-backend .`
3. Push: `docker push yourusername/hello-doc-backend`
4. Pull from anywhere: `docker pull yourusername/hello-doc-backend`

---

## 📚 Resources

- **Docker Official Docs**: https://docs.docker.com/
- **Docker Best Practices**: https://docs.docker.com/develop/dev-best-practices/
- **Docker Hub**: https://hub.docker.com/
- **Interactive Tutorial**: https://docker-curriculum.com/

---

## 💡 Quick Tips

1. **Keep images small**: Use alpine versions (node:18-alpine not node:18)
2. **Use .dockerignore**: Exclude unnecessary files like node_modules
3. **Cache layers**: Order Dockerfile commands for better caching
4. **Health checks**: Add health checks in docker-compose
5. **Logs**: Always check logs when something goes wrong: `docker logs container_id`

---

Happy Docker Learning! 🚀
