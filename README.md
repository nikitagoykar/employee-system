# Fullstack Employee Project - Docker Setup

This document explains how to build and run the **Backend** and **Frontend** of the Fullstack Employee project using Docker.

---

## 🚀 Prerequisites
Make sure you have the following installed:
- [Docker](https://docs.docker.com/get-docker/)
- Git (optional, if pulling from a repository)

---

## 🛠️ Backend Setup

1. Navigate to the backend directory:
   ```
   cd backend
    ```
   
2. Build the backend Docker image:
```
docker build -t backend-employee .
```

3. Run the backend container:
```
docker run -d -p 8080:80 backend-employee
```
📍 The backend will be available at: http://localhost:8080

## Frontend Setup

1. Navigate to the frontend directory:
  ```
cd frontend
   ```

2. Build the frontend Docker image:
```
docker build -t frontend-employee .
```

3. Run the frontend container:
```
docker run -d -p 3000:80 frontend-employee
```
📍 The frontend will be available at: http://localhost:3000

---
#### Docker Command Notes

docker build -t <image-name> . → Builds a Docker image with a tag (name).

docker run -d -p <host-port>:<container-port> <image-name> → Runs a container in detached mode and maps ports.

-d → Detached mode (runs in background).

-p → Port mapping (host:container).

---
#### ⚡ Optional: Using Docker Compose

Instead of running containers separately, you can use docker-compose to manage both services.

Create a file named docker-compose.yml in the project root:
```
version: "3.8"
services:
  backend:
    build: ./backend
    container_name: backend-employee
    ports:
      - "8080:80"

  frontend:
    build: ./frontend
    container_name: frontend-employee
    ports:
      - "3000:80"
    depends_on:
      - backend

```

- Run both services together:
```
docker-compose up -d
```

- Stop all services:
```
docker-compose down
```

#### ✅ Summary

Backend runs on http://localhost:8080

Frontend runs on http://localhost:3000

Use either direct docker run commands or docker-compose for easier management.