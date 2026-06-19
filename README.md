# 🚀 Containerized Multi-Service Application using Docker Compose

## 📌 Project Overview

This project demonstrates how to containerize and deploy a multi-service web application using **Docker Compose**. The application consists of three interconnected services:

* **Nginx** – Web server
* **PHP** – Application service
* **MySQL** – Database service

Docker Compose is used to orchestrate all services, while Docker volumes provide persistent storage for the MySQL database and Docker networking enables seamless communication between containers.

---

# 🏗️ Architecture

```
                    User Browser
                         │
                         ▼
                EC2 Ubuntu Instance
                         │
                  Docker Engine
                         │
                  Docker Compose
                         │
        ┌──────────┬──────────┬──────────┐
        ▼          ▼          ▼
     Nginx      PHP App      MySQL
   Container   Container    Container
        │                      │
        └──────────┬───────────┘
                   ▼
             Docker Network
                   │
                   ▼
          Docker Volume (Persistent Data)
```

---

# ✨ Features

* Multi-container application deployment
* Docker Compose orchestration
* Custom Docker image creation
* Nginx web server configuration
* PHP application container
* MySQL database container
* Docker networking between services
* Persistent storage using Docker volumes
* Automatic container restart policy
* Professional project documentation

---

# 🛠️ Technologies Used

* Docker
* Docker Compose
* Ubuntu Linux
* Nginx
* PHP 8.2
* MySQL 8
* Git
* GitHub

---

# 📂 Project Structure

```
docker-compose-multi-service-app/
│
├── app/
│   ├── Dockerfile
│   └── index.php
│
├── nginx/
│   └── default.conf
│
├── mysql/
│   └── init.sql
│
├── architecture/
│   └── architecture.png
│
├── commands/
│   └── commands.md
│
├── screenshots/
│
├── docker-compose.yml
├── README.md
└── .gitignore
```

---

# ⚙️ Prerequisites

* AWS EC2 Ubuntu Instance
* Docker
* Docker Compose
* Git
* GitHub Account
* SSH Access

---

# 🚀 Deployment Steps

### 1. Clone Repository

```bash
git clone https://github.com/patelnishka/docker-compose-multi-service-app
```

---

### 2. Navigate to Project

```bash
cd docker-compose-multi-service-app
```

---

### 3. Build and Start Containers

```bash
docker compose up -d --build
```

---

### 4. Verify Running Containers

```bash
docker ps
```

---

### 5. Open Application

```
http://<EC2-PUBLIC-IP>
```

---

# 🐳 Docker Services

## Nginx

* Serves the web application
* Forwards PHP requests
* Listens on Port 80

---

## PHP

* Runs the application
* Built using a custom Dockerfile
* Executes PHP code

---

## MySQL

* Stores application data
* Uses Docker Volume
* Automatically initializes the database

---

# 🌐 Docker Networking

Docker Compose automatically creates a dedicated bridge network allowing secure communication between:

* Nginx Container
* PHP Container
* MySQL Container

---

# 💾 Persistent Storage

A Docker volume is attached to the MySQL container to ensure database files remain available even if the container is recreated.

---

# 🧪 Testing Performed

* Verified Docker installation
* Built custom Docker image
* Started multi-container application
* Verified container health
* Accessed application using EC2 Public IP
* Tested Docker networking
* Verified Docker volume creation
* Restarted all containers successfully
* Confirmed application availability after restart

---

# 📸 Project Screenshots

The `screenshots` folder contains:

* Docker Version
* Docker Compose Version
* Project Directory Structure
* Docker Image Build
* Running Containers
* Docker Compose Status
* Docker Networks
* Docker Volumes
* Application Running in Browser
* Container Logs

---

# 📚 Commands Documentation

All important Docker and Docker Compose commands used during the project are available in:

```
commands/commands.md
```

---

# 🎯 Learning Outcomes

Through this project, I gained practical experience with:

* Docker containerization
* Dockerfile creation
* Docker Compose
* Multi-container deployment
* Nginx configuration
* PHP application deployment
* MySQL container management
* Docker networking
* Docker volumes
* Container lifecycle management
* Linux administration
* Git & GitHub workflow

---

# 🚀 Future Enhancements

* Add HTTPS using SSL/TLS
* Configure a custom domain
* Integrate a CI/CD pipeline using GitHub Actions
* Deploy on Amazon ECS
* Add Redis caching
* Implement container health checks
* Add monitoring with Prometheus and Grafana

---

# 👩‍💻 Author

**Nishka Patel**

Aspiring Cloud & DevOps Engineer

GitHub: https://github.com/patelnishka

---

## ⭐ If you found this project useful, consider giving it a Star!
