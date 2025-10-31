# 🐳 Docker Basics

This repository contains example Docker configuration files demonstrating **basic container creation and management**.  
It covers commands, image optimization tips, and examples using HTTP servers, tar exports/imports, and Docker instructions like `RUN`, `CMD`, and `ENTRYPOINT`.

---

## ⚙️ Commands

### **Build an Image**
```bash
docker image build -t <image_name:tag> .
```
Example:
```bash
docker image build -t myweb:1 .
```

---

### **Run a Container**
```bash
docker container run -p <local_port>:<container_port> \
    -v <host_volume_path>:<container_volume_path> \
    -t <image_name>
```
Or use:
```bash
docker container run -P <image_name>
```
> 📝 The `-P` flag automatically maps exposed ports defined in the Dockerfile.

---

## 🧩 RUN vs CMD vs ENTRYPOINT

| Instruction | Purpose | Example |
|--------------|----------|----------|
| `RUN` | Executes commands **during image build** (creates a new image layer). | `RUN apt-get update && apt-get install -y nginx` |
| `CMD` | Defines the **default command** that runs when the container starts. | `CMD ["nginx", "-g", "daemon off;"]` |
| `ENTRYPOINT` | Configures the container to run as an **executable**. | `ENTRYPOINT ["python3"]` |

You can combine `ENTRYPOINT` with `CMD` to pass default arguments.

---

## 🧱 Reducing Container Size

To optimize and minimize your Docker images:

- ✅ **Combine commands** using `&& \` to reduce layers.
  ```dockerfile
  RUN apt-get update && \
      apt-get install -y nginx && \
      apt-get clean
  ```
- ✅ **Use smaller base images**, such as `alpine` instead of `ubuntu` or `debian`.
- ✅ **Export and import** containers as tar files when needed:
  ```bash
  docker export <container_id> -o container.tar
  docker import container.tar <new_image_name>
  ```

---

## 🌐 Examples Included

This repository includes examples demonstrating:
- Using `COPY`, `ADD`, `RUN`, `CMD`, and `ENTRYPOINT`
- Exporting and importing containers using tar files
- Running a web server using `httpd` for web access
- Techniques to **reduce image size** and improve efficiency

---

## 📚 References

- [Docker Documentation](https://docs.docker.com/)
- [Best practices for writing Dockerfiles](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
