# Docker Basic Commands Cheat Sheet

## Managing Docker Images
| Command | Description |
| ------- | ----------- |
| `docker images` | List all Docker images on your system. |
| `docker pull <image>` | Download a Docker image from Docker Hub (e.g., `docker pull ubuntu`). |
| `docker rmi <image>` | Remove a specific image from your system. |
| `docker rmi $(docker images -q)` | Remove all Docker images. |

---

## Managing Containers
| Command | Description |
| ------- | ----------- |
| `docker ps` | List all running containers. |
| `docker ps -a` | List all containers, including stopped ones. |
| `docker run <image>` | Create and start a new container from an image. |
| `docker run -it <image>` | Run a container in interactive mode with a terminal (e.g., `docker run -it ubuntu bash`). |
| `docker start <container>` | Start a stopped container. |
| `docker stop <container>` | Stop a running container. |
| `docker restart <container>` | Restart a container. |
| `docker rm <container>` | Remove a specific container. |
| `docker rm $(docker ps -aq)` | Remove all stopped containers. |

---

## Inspecting Containers
| Command | Description |
| ------- | ----------- |
| `docker logs <container>` | View logs of a container. |
| `docker inspect <container>` | View detailed information about a container. |
| `docker stats` | Show real-time resource usage statistics for running containers. |
| `docker top <container>` | Display running processes in a container. |

---

## Networking
| Command | Description |
| ------- | ----------- |
| `docker network ls` | List all Docker networks. |
| `docker network create <network_name>` | Create a custom Docker network. |
| `docker network connect <network_name> <container>` | Connect a container to a network. |
| `docker network disconnect <network_name> <container>` | Disconnect a container from a network. |
| `docker run --network <network_name> <image>` | Run a container on a specific network. |

---

## Volumes (Persistent Storage)
| Command | Description |
| ------- | ----------- |
| `docker volume ls` | List all Docker volumes. |
| `docker volume create <volume_name>` | Create a new volume. |
| `docker run -v <volume_name>:/path/in/container <image>` | Attach a volume to a container. |
| `docker volume inspect <volume_name>` | View detailed information about a volume. |
| `docker volume rm <volume_name>` | Remove a specific volume. |
| `docker volume prune` | Remove all unused volumes. |

---

## Building and Managing Dockerfiles
| Command | Description |
| ------- | ----------- |
| `docker build -t <image_name>:<tag> .` | Build an image from a `Dockerfile` in the current directory. |
| `docker tag <image> <new_image_name>:<tag>` | Tag an image with a new name. |
| `docker push <image>:<tag>` | Push an image to Docker Hub or a private registry. |
| `docker history <image>` | View the history of an image. |

---

## Docker Compose
| Command | Description |
| ------- | ----------- |
| `docker-compose up` | Start all services defined in a `docker-compose.yml` file. |
| `docker-compose down` | Stop and remove all services defined in a `docker-compose.yml` file. |
| `docker-compose ps` | List all services managed by Docker Compose. |
| `docker-compose logs` | View logs for all services. |

---

## System Cleanup
| Command | Description |
| ------- | ----------- |
| `docker system prune` | Remove all unused data (containers, images, volumes, networks). |
| `docker system df` | Show disk usage by Docker objects. |
| `docker image prune` | Remove dangling images (images not used by any container). |
| `docker container prune` | Remove stopped containers. |
| `docker volume prune` | Remove unused volumes. |

---