# RUN THE JENKINS CONTAINER — STEP 1/4

---

## Prepare HOST directories (persistent)

```bash
sudo mkdir -p /home/mirko/jenkins_host_home
sudo chown -R 2000:2000 /home/mirko/jenkins_host_home
sudo chmod -R 770 /home/mirko/jenkins_host_home

sudo mkdir -p /home/mirko/jenkins_host_cache/gradle
sudo mkdir -p /home/mirko/jenkins_host_cache/pub
sudo mkdir -p /home/mirko/jenkins_host_cache/cargo
sudo chown -R 2000:2000 /home/mirko/jenkins_host_cache
sudo chmod -R 770 /home/mirko/jenkins_host_cache
```

Start the Jenkins Docker container via: compose build via your compose.yaml file

```bash
docker compose up -d --build
docker compose up -d --build --pull=never
docker compose down
docker compose logs -f
docker compose ps
```

Check ownership and permissions of the Jenkins workspace:

```bash
ls -ld /home/mirko/jenkins_home_host_mount
```

---

# RUN THE JENKINS CONTAINER — STEP 2/4

Enter the jenkins container shell:

```bash
cd jenkins
docker exec -it jenkins_sudoku_container bash
```

---

# RUN THE JENKINS CONTAINER — STEP 3/4

Print initial admin password:

```bash
cat /var/jenkins_home/secrets/initialAdminPassword
exit
```

---

# RUN THE JENKINS CONTAINER — STEP 4/4

Open Jenkins UI:

```
http://localhost:8080
```

Configure Pipeline Job:

- Select "Pipeline"
- Configure GitHub repository
- Jenkins will CHECK OUT SOURCE CODE into its dynamic workspace
- Select path to Jenkinsfile

IMPORTANT:

- Source code lives in Jenkins workspace at runtime
- Source code is NOT baked into any container image
- Build containers receive source code via bind mount

---

# RUN THE FLUTTER CONTAINER — DEBUGGING ONLY

```bash
docker run -it --rm \
  -v /home/mirko/jenkins_host_cache:/var/jenkins_home/workspace/Flutter_Docker_Pipeline/jenkins_container_cache \
  -v /home/mirko/jenkins_host_home:/var/jenkins_home/workspace/Flutter_Docker_Pipeline/jenkins_container_workspace \
  mirkoth/flutter_rust_env:latest \
  /bin/bash

docker run -it \
  -v /home/mirko/jenkins_host_cache:/var/jenkins_home/workspace/Flutter_Docker_Pipeline/jenkins_container_cache \
  -v /home/mirko/jenkins_host_home:/var/jenkins_home/workspace/Flutter_Docker_Pipeline/jenkins_container_workspace \
  mirkoth/flutter_rust_env:latest \
  /bin/bash
```

---

# CI Workflow: GitHub → Jenkins (container) → flutter_rust_env (build container)

```
Azure VM
 └─ docker build flutter_rust_env
 └─ docker push flutter_rust_env (Docker Hub or GHCR)

Local PC (WSL)
 └─ docker pull flutter_rust_env
 └─ Jenkins runs locally
 └─ Builds & deploys app
```

---

# CORE CONCEPTS (IMPORTANT)

- Jenkins workspaces are DYNAMIC and EPHEMERAL  
  (Flutter_Docker_Pipeline, Flutter_Docker_Pipeline@2, @3, …)

- Build caches (Gradle / Pub / Cargo) MUST be STABLE  
  and MUST NOT live under the Jenkins workspace

- Workspace = source code + build outputs (throw-away)
- Container HOME / CACHE = persistent caches

---

# Volumes & Bind Mounts

```
-v $WORKSPACE:/sudoku_app
-v /home/mirko/jenkins_host_cache/gradle:/home/jenkins/.gradle
-v /home/mirko/jenkins_host_cache/pub:/home/jenkins/.pub-cache
-v /home/mirko/jenkins_host_cache/cargo:/home/jenkins/.cargo
```

---

# SUMMARY (Golden CI Rule)

Workspace  = dynamic, disposable sandbox  
Home dir   = stable, persistent caches  

NEVER store caches under $FLUTTER_CONTAINER_WORKSPACE

---

# Docker bind mount syntax

```bash
docker run -v <host-path>:<container-path>[:opts]
```

Example:

```bash
docker run \
  -v $FLUTTER_CONTAINER_WORKSPACE:/sudoku_app \
  -v /home/mirko/jenkins_host_cache/gradle:/home/jenkins/.gradle \
  -v /home/mirko/jenkins_host_cache/pub:/home/jenkins/.pub-cache \
  -v /home/mirko/jenkins_host_cache/cargo:/home/jenkins/.cargo
```

---

# Options / Purpose

| Option | Purpose |
|--------|---------|
| `-d` | Run in background |
| `--name jenkins_container_sudoku` | Name the container |
| `-p 8080:8080` | Jenkins web UI |
| `-p 50000:50000` | Jenkins agents |
| `-v …:/var/jenkins_home` | Persist Jenkins data |
| `-v …:/FLUTTER_CONTAINER_WORKSPACE` | Persist Jenkins build data |
| `-v /var/run/docker.sock:/var/run/docker.sock` | Let Jenkins control Docker |
| `jenkins_container_sudoku:lts` | Jenkins image |

---

# DIFFERENT EXECUTION CONTEXTS

1) Host (WSL2 / Linux)  
   - Owns Docker daemon  
   - Owns persistent volumes  

2) Jenkins container (runtime)  
   - Runs Jenkins  
   - Performs Git checkout into dynamic workspaces  
   - Owns pipeline orchestration  

3) Flutter build container  
   - Stateless  
   - Receives source code via bind mount from Jenkins workspace  
   - Uses host-mounted caches  

---

# 🔐 Store Secrets in Jenkins

Go to:

```
Manage Jenkins → Credentials → Global
```

Create:

## 1️⃣ Secret File

Kind: Secret file  
ID: KEYSTORE_FILE  
Upload your upload-keystore.jks  

## 2️⃣ Secret Text (3 entries)

Create three Secret Text credentials:

| ID | Value |
|----|-------|
| KEYSTORE_PASSWORD | your keystore password |
| KEY_PASSWORD | your key password |
| KEY_ALIAS | upload |