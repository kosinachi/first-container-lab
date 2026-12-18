# 🐳 Your First Docker Container: A Hands-on Containerization Lab

![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Alpine-FCC624?logo=linux&logoColor=black)
![NGINX](https://img.shields.io/badge/Web_Server-NGINX-009639?logo=nginx&logoColor=white)
![Git](https://img.shields.io/badge/Version_Control-Git-F05032?logo=git&logoColor=white)

## 📌 Project Overview

This project documents my hands-on journey learning Docker fundamentals and container management.

The lab covers creating and running containers, understanding container lifecycles, exposing application ports, inspecting logs, executing commands inside running containers, and publishing project documentation to GitHub.

The objective is to understand how Docker works in practice and build a foundation for containerizing real-world applications.

## 🛠️ Technologies Used

- **Docker:** Containerization platform.
- **Alpine Linux:** Lightweight Linux distribution used as a Docker image.
- **NGINX:** Web server used to demonstrate port mapping and container networking.
- **Git:** Version control.
- **GitHub:** Remote repository hosting.
- **macOS Terminal:** Command-line environment.

---

# 🚀 Step 1: Create Your First Container

## 1.1 Create the Project Directory and Initialize Git

Create a dedicated directory for the Docker lab and initialize Git.

```bash
mkdir -p ~/first-container && cd ~/first-container
git init
```

### Explanation

- `mkdir -p` creates the project directory.
- `cd` navigates into the directory.
- `git init` initializes a new Git repository.

**Why this matters:** Keeping each lab in its own directory makes project organization and version control easier.

## 1.2 Run a Container in the Foreground

```bash
docker run alpine echo "Hello, container!"
```

### Explanation

- `docker run` creates and starts a container.
- `alpine` specifies the Docker image.
- `echo` prints a message.
- `"Hello, container!"` is the output.

Docker checks whether the Alpine image exists locally. If it doesn't, Docker downloads it from Docker Hub.

The container executes the command and exits when the command finishes.

**Expected Output:**

```text
Hello, container!
```

## 1.3 Confirm the Container Has Exited

```bash
docker ps -a
```

### Explanation

- `docker ps` displays running containers.
- `-a` displays all containers, including stopped containers.

The Alpine container should appear with an `Exited (0)` status.

Exit code `0` indicates that the command completed successfully.

**Key Learning:** Containers are not automatically deleted when their processes finish. They remain available until explicitly removed.

---

# 🔄 Step 2: Understand the Docker Container Lifecycle

This step demonstrates how containers move between running and stopped states.

## 2.1 Run a Long-Lived Container

```bash
docker run -d --name lifecycle-demo alpine sleep 3600
```

### Explanation

- `docker run` creates and starts a container.
- `-d` runs the container in detached mode (background).
- `--name lifecycle-demo` assigns a custom name.
- `alpine` specifies the image.
- `sleep 3600` keeps the container running for one hour.

Docker returns the container ID after starting it.

**Why this matters:** A container stays running while its main process is active. Using `sleep 3600` allows us to observe the container lifecycle.

## 2.2 Check the Running State

```bash
docker ps
```

Displays all currently running containers.

Next, inspect the container's current state:

```bash
docker inspect --format='{{.State.Status}}' lifecycle-demo
```

**Expected Output:**

```text
running
```

### Explanation

`docker inspect` retrieves detailed information about a container.

The Go template `{{.State.Status}}` extracts only the current state.

Other possible states include:

- `created`
- `running`
- `paused`
- `restarting`
- `exited`

**Key Learning:** Every container has a lifecycle, and understanding its current state is essential for troubleshooting.

## 2.3 Stop the Container

```bash
docker stop lifecycle-demo
```

### Explanation

Docker sends a SIGTERM signal to the container's main process and waits for it to stop gracefully.

If the process does not stop within the configured grace period, Docker sends SIGKILL.

The container becomes stopped but is not deleted.

**Key Learning:** Stopping a container and removing a container are two different operations.

---

# ▶️ Step 3: Start, Restart and Remove Containers

## 3.1 Start a Previously Stopped Container

```bash
docker start lifecycle-demo
```

Check its status:

```bash
docker ps
```

### Explanation

`docker start` starts an existing stopped container.

Unlike `docker run`, it does not create a new container.

It retains:

- The same container ID.
- The same container name.
- The same writable filesystem layer.

## 3.2 Restart the Container

```bash
docker restart lifecycle-demo
```

### Explanation

`docker restart` stops and starts an existing container.

This is useful when recovering a service or restarting an application after configuration changes.

## 3.3 Remove the Container

First, stop it:

```bash
docker stop lifecycle-demo
```

Then remove it:

```bash
docker rm lifecycle-demo
```

### Explanation

- `docker stop` stops the running container.
- `docker rm` removes the stopped container.

Removing a container deletes its writable filesystem layer. Data not stored in persistent volumes or elsewhere will be lost.

The Alpine image remains available locally.

To verify removal:

```bash
docker ps -a
```

The `lifecycle-demo` container should no longer appear.

**Key Learning:** Docker images and containers are different. Removing a container does not automatically remove its image.

---

# 🌐 Step 4: Exposing Container Ports

Containers are isolated from the host machine's network by default.

Port mapping allows external traffic to reach an application running inside a container.

## 4.1 Run NGINX With Port Mapping

```bash
docker run -d --name web -p 8080:80 nginx
```

### Explanation

- `docker run` creates and starts a container.
- `-d` runs it in the background.
- `--name web` assigns the container a name.
- `-p 8080:80` maps host port 8080 to container port 80.
- `nginx` specifies the NGINX Docker image.

The mapping follows this format:

```text
HOST_PORT:CONTAINER_PORT
```

In this example:

```text
MacBook (8080) → Docker Container (80) → NGINX
```

## 4.2 Verify the Port Mapping

```bash
docker port web
```

This displays the published ports.

Next, test the web server:

```bash
curl -I http://localhost:8080
```

### Expected Result

You should receive an HTTP response similar to:

```text
HTTP/1.1 200 OK
Server: nginx
```

You can also open the following address in your browser:

**[http://localhost:8080](http://localhost:8080)**

You should see the NGINX welcome page.

**Key Learning:** Port mapping makes services running inside containers accessible through ports on the host machine.

---

# 📋 Step 5: Reading Container Logs

Docker captures the standard output and standard error streams generated by container processes.

These logs are useful when troubleshooting applications.

## 5.1 View the Full Container Logs

```bash
docker logs web
```

### Explanation

Displays the output generated by the NGINX container.

This includes startup messages and access logs from requests made to the web server.

## 5.2 Follow Logs in Real Time

```bash
docker logs -f --tail 20 web
```

### Explanation

- `docker logs` displays container logs.
- `-f` follows new log entries in real time.
- `--tail 20` displays the last 20 existing lines before following new entries.

Open another terminal window and execute:

```bash
curl http://localhost:8080
```

Return to the terminal displaying the logs.

You should see a new access log entry generated by the HTTP request.

Press `Ctrl + C` to stop following the logs.

> **Important:** Pressing `Ctrl + C` here stops the log-following command, not the NGINX container.

**Key Learning:** Logs provide visibility into what is happening inside a container without requiring access to its filesystem.

---

# 💻 Step 6: Executing Commands Inside a Running Container

Docker provides the `exec` command to run additional processes inside an existing running container.

## 6.1 Run a One-Off Command

```bash
docker exec web nginx -v
```

### Explanation

- `docker exec` executes a command inside an existing container.
- `web` identifies the running container.
- `nginx -v` displays the installed NGINX version.

**Expected Output:**

```text
nginx version: nginx/...
```

The exact version depends on the image pulled.

## 6.2 Open an Interactive Shell

```bash
docker exec -it web bash
```

### Explanation

- `docker exec` executes a process inside the running container.
- `-i` keeps standard input open.
- `-t` allocates a pseudo-terminal.
- `web` identifies the container.
- `bash` opens an interactive Bash shell.

Once inside the container, try the following commands:

**List files and directories:**

```bash
ls
```

**Display the default NGINX website files:**

```bash
ls /usr/share/nginx/html
```

**Display the NGINX configuration file:**

```bash
cat /etc/nginx/nginx.conf
```

To leave the container shell:

```bash
exit
```

> **Important:** Exiting an interactive shell opened with `docker exec` does not stop the main container process.

## 6.3 Clean Up the NGINX Container

```bash
docker stop web && docker rm web
```

### Explanation

- `docker stop web` gracefully stops the NGINX container.
- `&&` executes the next command only if the previous command succeeds.
- `docker rm web` removes the stopped container.

The NGINX image remains cached locally for future use.

**Key Learning:** `docker exec` allows you to troubleshoot and inspect running containers without creating another container.

---

# 📦 Step 7: Document and Push the Project to GitHub

The final step is to document the practical work and publish the repository.

## 7.1 Create the README File

From the project root directory:

```bash
touch README.md
```

This creates an empty README file if one does not already exist.

## 7.2 Document the Project

Add your project description, commands and explanations to `README.md`.

You can use VS Code or another text editor to write the documentation.

To inspect the README from the terminal:

```bash
cat README.md
```

## 7.3 Check Git Status

```bash
git status
```

Displays the current state of the working directory.

## 7.4 Stage Your Changes

```bash
git add README.md
```

Stages the README file for the next commit.

Check the staged changes:

```bash
git status
```

## 7.5 Commit Your Work

```bash
git commit -m "docs: add README for first container lab"
```

### Explanation

- `git commit` records a snapshot of staged changes.
- `-m` specifies the commit message.
- `docs:` identifies this as a documentation change.

If Git asks you to configure your identity, run:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Use your actual Git identity details.

## 7.6 Push the Project to GitHub

First, create an empty repository on GitHub.

Then connect your local repository to the remote repository:

```bash
git remote add origin <your-repo-url>
```

Replace `<your-repo-url>` with your actual GitHub repository URL.

Rename your branch to `main`:

```bash
git branch -M main
```

Push your project to GitHub:

```bash
git push -u origin main
```

### Explanation

- `git remote add origin` connects the local repository to GitHub.
- `git branch -M main` renames the current branch to `main`.
- `git push -u origin main` uploads your commits and configures the upstream branch.

GitHub authentication may require SSH or a personal access token. You can also use GitHub CLI authentication with `gh auth login`.

---

# 📚 Docker Commands Reference

The following commands summarize the most important concepts covered in this lab.

| Command | Purpose |
|:---|:---|
| `docker run` | Creates and starts a container |
| `docker ps` | Lists running containers |
| `docker ps -a` | Lists all containers |
| `docker stop` | Stops a container |
| `docker start` | Starts a stopped container |
| `docker restart` | Restarts a container |
| `docker rm` | Removes a container |
| `docker images` | Lists downloaded images |
| `docker pull` | Downloads an image |
| `docker logs` | Displays container logs |
| `docker exec` | Executes commands inside a running container |
| `docker inspect` | Displays detailed container information |
| `docker port` | Displays published ports |

---

# 🎯 Key Concepts Learned

Through this practical exercise, I gained experience with:

1. **Docker Images:** Understanding images as templates used to create containers.
2. **Docker Containers:** Creating and running isolated application environments.
3. **Container Lifecycle:** Understanding how containers are created, started, stopped, restarted and removed.
4. **Detached Mode:** Running containers in the background.
5. **Port Mapping:** Making containerized services accessible from the host machine.
6. **Container Logs:** Monitoring application output and troubleshooting.
7. **Docker Exec:** Running commands and opening interactive shells inside running containers.
8. **Git and GitHub:** Documenting, version-controlling and publishing practical work.

---

# 🔧 Troubleshooting

## Docker Daemon Not Running

**Error:**

```text
Cannot connect to the Docker daemon
```

**Solution:**

Start Docker Desktop on macOS and wait until Docker is running.

## Port Already Allocated

**Error:**

```text
port is already allocated
```

**Solution:**

Another application or container is already using port `8080`.

Check running containers:

```bash
docker ps
```

Stop and remove the conflicting container if appropriate, or use another host port:

```bash
docker run -d --name web -p 8081:80 nginx
```

## Container Not Running

Check all containers:

```bash
docker ps -a
```

Inspect the container logs:

```bash
docker logs <container-name>
```

## Git Push Rejected

Ensure the remote repository exists and that your local branch is correctly configured.

```bash
git remote -v
git branch
git status
```

---

# 🏁 Conclusion

This lab provided practical experience with Docker fundamentals, from running a simple Alpine Linux container to deploying an NGINX web server inside a container.

I also learned how to manage container lifecycles, expose application ports, inspect logs, execute commands inside containers, and document my work using Git and GitHub.

### Next Learning Objective

Move from running existing Docker images to building custom Docker images using Dockerfiles and containerizing a real-world application.

---

## 👨‍💻 Project Information

| Detail | Description |
|:---|:---|
| Project | Your First Docker Container |
| Platform | macOS |
| Tools | Docker, Alpine Linux, NGINX, Git and GitHub |
| Focus | Docker Fundamentals and Container Management |
| Status | Completed |

**Learning by doing. Building practical DevOps skills one container at a time.** 🚀