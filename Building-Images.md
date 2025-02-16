# Building Docker Images Cheat Sheet

## Overview
Docker images are created using a `Dockerfile`, which contains a set of instructions to configure and customize the image. Below are essential commands and best practices for building, tagging, and managing Docker images.

---

## Building an Image
| Command | Description |
| ------- | ----------- |
| `docker build -t <image_name>:<tag> .` | Build an image from a `Dockerfile` in the current directory. The `-t` flag assigns a name and optional tag (e.g., `myapp:latest`). |
| `docker build -f <path_to_dockerfile> -t <image_name>:<tag> .` | Specify a custom `Dockerfile` location. |
| `docker build --no-cache -t <image_name>:<tag> .` | Build an image without using the cache, forcing Docker to re-run all steps in the `Dockerfile`. |
| `docker build --build-arg <key>=<value> -t <image_name>:<tag> .` | Pass build arguments (e.g., environment variables) to the image during the build process. |

---

## Tagging Images
| Command | Description |
| ------- | ----------- |
| `docker tag <source_image>:<tag> <new_image>:<new_tag>` | Assign a new tag to an existing image. For example, rename `myapp:latest` to `myapp:v1.0`. |
| `docker tag <image>:<tag> <repository>/<image>:<tag>` | Add a tag for pushing the image to a repository (e.g., Docker Hub or a private registry). |

---

## Managing Build Context
| Command | Description |
| ------- | ----------- |
| `docker build -t <image_name>:<tag> <context>` | Specify the build context (the directory where the `Dockerfile` and dependencies are located). Default is `.` (current directory). |
| `.dockerignore` | Use a `.dockerignore` file to exclude unnecessary files from the build context (e.g., `node_modules`, `.git`, or large files). |

Example `.dockerignore`:
```plaintext
node_modules/
.git/
*.log
```

---

## Inspecting Build History
| Command | Description |
| ------- | ----------- |
| `docker history <image>:<tag>` | Show the build history of an image, including the layers and their sizes. |
| `docker image inspect <image>:<tag>` | View detailed metadata about an image (e.g., size, build arguments, labels). |

---

## Example Dockerfile
Here’s a simple example to build a Node.js application image:

```dockerfile
# Base image
FROM node:16

# Set working directory
WORKDIR /app

# Copy application files
COPY package.json ./
COPY package-lock.json ./
COPY ./src ./src

# Install dependencies
RUN npm install

# Expose application port
EXPOSE 3000

# Start the application
CMD ["npm", "start"]
```

---

## Best Practices for Building Images
1. **Minimize Layers:** Each `RUN`, `COPY`, and `ADD` instruction creates a new layer. Combine commands where possible (e.g., `RUN apt-get update && apt-get install -y curl`).
2. **Use `.dockerignore`:** Exclude unnecessary files to reduce image size and speed up builds.
3. **Use Official Base Images:** Leverage trusted and lightweight base images (e.g., `alpine` for minimal Linux distributions).
4. **Tag Properly:** Use descriptive tags like `v1.0`, `latest`, or `dev` to organize image versions.
5. **Build for Specific Architectures:** Use the `--platform` flag to target specific architectures (e.g., `linux/amd64`, `linux/arm64`).

---

## Pushing Images to a Repository
| Command | Description |
| ------- | ----------- |
| `docker push <repository>/<image>:<tag>` | Push an image to a remote repository (e.g., Docker Hub or a private registry). |
| `docker login` | Authenticate with a Docker registry (e.g., Docker Hub). |
| `docker logout` | Log out from a Docker registry. |

Example:
```bash
docker tag myapp:latest myrepo/myapp:v1.0
docker push myrepo/myapp:v1.0
```
