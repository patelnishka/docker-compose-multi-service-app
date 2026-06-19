# Docker Compose Multi-Service Application - Commands Used

This document contains the important commands used during the deployment of the **Containerized Multi-Service Application using Docker Compose** project.

---

# 1. Verify Docker Installation

```bash
docker --version
```

```bash
docker compose version
```

---

# 2. Check Docker Environment

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

List Docker images:

```bash
docker images
```

List Docker networks:

```bash
docker network ls
```

List Docker volumes:

```bash
docker volume ls
```

---

# 3. Create Project Structure

```bash
mkdir -p ~/docker-compose-project
cd ~/docker-compose-project

mkdir app nginx mysql

touch docker-compose.yml
touch app/Dockerfile
touch app/index.php
touch nginx/default.conf
touch mysql/init.sql
```

---

# 4. Build Docker Image

Navigate to the application directory:

```bash
cd app
```

Build the Docker image:

```bash
docker build -t php-app .
```

Verify image creation:

```bash
docker images
```

---

# 5. Deploy Multi-Service Application

Return to the project directory:

```bash
cd ..
```

Build and start all containers:

```bash
docker compose up -d --build
```

View running services:

```bash
docker compose ps
```

---

# 6. Verify Running Containers

```bash
docker ps
```

---

# 7. View Container Logs

View logs for all services:

```bash
docker compose logs
```

View recent logs:

```bash
docker compose logs --tail=20
```

---

# 8. Verify Services

Check Nginx version:

```bash
docker exec -it nginx-server nginx -v
```

Check PHP version:

```bash
docker exec -it php-app php -v
```

Check MySQL version:

```bash
docker exec -it mysql-db mysql --version
```

---

# 9. Docker Networking

List available Docker networks:

```bash
docker network ls
```

Inspect the application network:

```bash
docker network inspect docker-compose-project_app-network
```

---

# 10. Docker Volumes

List Docker volumes:

```bash
docker volume ls
```

Inspect the MySQL volume:

```bash
docker volume inspect docker-compose-project_mysql-data
```

---

# 11. Restart Application

Restart all services:

```bash
docker compose restart
```

Verify containers:

```bash
docker ps
```

---

# 12. Stop and Start Application

Stop all services:

```bash
docker compose down
```

Start all services:

```bash
docker compose up -d
```

---

# 13. Verify Project Structure

```bash
tree
```

---

# 14. Git Commands

Check repository status:

```bash
git status
```

Stage all changes:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Complete Containerized Multi-Service Application using Docker Compose"
```

Push to GitHub:

```bash
git push origin main
```

---

# Project Outcome

- Successfully built a custom PHP Docker image.
- Deployed a multi-container application using Docker Compose.
- Configured Nginx as the web server.
- Configured MySQL as the backend database.
- Created Docker networks for inter-container communication.
- Used Docker volumes for persistent database storage.
- Verified application deployment through a web browser.
- Documented the complete implementation using GitHub.