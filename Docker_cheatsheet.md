# Docker Command Cheat Sheet

## 1. Docker Basics

| Command | Description |
|---|---|
| `docker --version` | Show Docker version |
| `docker info` | Display system-wide information |
| `docker help` | Show help |
| `docker images` | List all images |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers, including stopped containers |
| `docker pull <image>` | Pull an image from Docker Hub |
| `docker run <image>` | Run a container from an image |
| `docker run -d <image>` | Run a container in detached mode |
| `docker run -it <image> bash` | Run a container in interactive mode |
| `docker stop <container-id>` | Stop a running container |
| `docker start <container-id>` | Start a stopped container |
| `docker restart <container-id>` | Restart a container |
| `docker rm <container-id>` | Remove a stopped container |
| `docker rmi <image-id>` | Remove an image |

> **Tip:** Use `docker ps -a` to find a container ID.

---

## 2. Images and Containers

| Command | Description |
|---|---|
| `docker build -t <name> .` | Build an image from a Dockerfile |
| `docker tag <src> <target>` | Tag an image |
| `docker inspect <container-id>` | Inspect container details |
| `docker logs <container-id>` | View container logs |
| `docker logs -f <container-id>` | View container logs in real time |
| `docker exec -it <container-id> bash` | Access a running container |
| `docker cp <src> <container-id>:/dest` | Copy a file to a container |
| `docker cp <container-id>:/src <dest>` | Copy a file from a container |
| `docker stats` | Show container resource usage |
| `docker top <container-id>` | Display running processes |
| `docker history <image>` | Show image history |
| `docker diff <container-id>` | Show changes in the container filesystem |

> **Tip:** Use `docker ps` to find a running container ID.

---

## 3. Networking and Volumes

### Networks

| Command | Description |
|---|---|
| `docker network ls` | List all networks |
| `docker network create <name>` | Create a network |
| `docker network inspect <name>` | Inspect a network |
| `docker network rm <name>` | Remove a network |
| `docker network connect <name> <container>` | Connect a container to a network |
| `docker network disconnect <name> <container>` | Disconnect a container from a network |

### Volumes

| Command | Description |
|---|---|
| `docker volume ls` | List all volumes |
| `docker volume create <name>` | Create a volume |
| `docker volume inspect <name>` | Inspect a volume |
| `docker volume rm <name>` | Remove a volume |
| `docker run -v <volume>:/path <image>` | Mount a volume inside a container |

### Ports

| Command | Description |
|---|---|
| `docker run -p <host-port>:<container-port> <image>` | Map a host port to a container port |
| `docker port <container-id>` | Show port mappings |

> **Tip:** Volumes are useful for persistent data.

---

## 4. Docker Compose

| Command | Description |
|---|---|
| `docker compose up` | Create and start containers |
| `docker compose up -d` | Create and start containers in detached mode |
| `docker compose down` | Stop and remove containers and networks |
| `docker compose ps` | List containers |
| `docker compose logs` | View logs |
| `docker compose logs -f` | View logs in real time |
| `docker compose restart` | Restart services |
| `docker compose stop` | Stop services |
| `docker compose start` | Start services |
| `docker compose build` | Build or rebuild services |
| `docker compose pull` | Pull the latest images |
| `docker compose config` | Validate and view the Compose file |
| `docker compose exec <service> bash` | Access a service container |

### Example `docker-compose.yml`

```yaml
version: "3"

services:
  web:
    image: nginx
    ports:
      - "80:80"

  db:
    image: mysql
    environment:
      - MYSQL_ROOT_PASSWORD=root
    volumes:
      - dbdata:/var/lib/mysql

volumes:
  dbdata:
```

> **Tip:** Docker Compose commonly uses a `docker-compose.yml` file.

---

## 5. Advanced Commands and Troubleshooting

| Command | Description |
|---|---|
| `docker system df` | Show Docker disk usage |
| `docker system prune` | Remove unused Docker data |
| `docker image prune` | Remove unused images |
| `docker container prune` | Remove stopped containers |
| `docker volume prune` | Remove unused volumes |
| `docker network prune` | Remove unused networks |
| `docker save <image> -o image.tar` | Save an image to a TAR file |
| `docker load -i image.tar` | Load an image from a TAR file |
| `docker export <container> -o container.tar` | Export a container filesystem |
| `docker import container.tar <image-name>` | Import a container TAR file as an image |
| `docker events` | View real-time Docker events |
| `docker stats` | View live container resource usage |
| `docker inspect <container/image>` | Display detailed information |
| `docker logs -f <container-id>` | Follow container logs |
| `docker run --rm <image>` | Run a container and remove it after exit |

> **Tip:** When troubleshooting, check the container logs first.

### Common Options

| Option | Description |
|---|---|
| `-d` | Detached mode |
| `-it` | Interactive terminal mode |
| `-p` | Publish a port |
| `--rm` | Remove the container after exit |
| `--name` | Set the container name |
| `--network` | Connect to a network |
| `-e` | Set an environment variable |

### Useful Links

- [Docker Hub](https://hub.docker.com/)
- [Docker Documentation](https://docs.docker.com/)
