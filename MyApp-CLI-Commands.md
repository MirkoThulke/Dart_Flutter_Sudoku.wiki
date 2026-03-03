# RUN THE JENKINS CONTAINER — STEP 1/4

---

## Prepare HOST directories (persistent)

```bash
sudo mkdir -p /home/mirko/jenkins_host_home
sudo chown -R 2000:2000 /home/mirko/jenkins_host_home
sudo chmod -R 770 /home/mirko/jenkins_host_home

sudo mkdir -p /home/mirko/jenkins_host_cache
sudo chown -R 2000:2000 /home/mirko/jenkins_host_cache
sudo chmod -R 770 /home/mirko/jenkins_host_cache
```

Start the Jenkins Docker container via your `compose.yaml` file:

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

Enter the Jenkins container shell:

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

- Select **Pipeline**
- Configure GitHub repository
- Jenkins CHECKS OUT SOURCE CODE into its dynamic workspace
- Select path to `Jenkinsfile`

IMPORTANT:

- Source code lives in Jenkins workspace at runtime
- Source code is NOT baked into any container image
- Build containers receive source code via bind mount
- Jenkins orchestrates builds but does NOT compile inside its own container

---

# RUN THE FLUTTER BUILD CONTAINER — DEBUGGING ONLY

```bash
docker run -it --rm \
  -v /home/mirko/jenkins_host_cache:/jenkins_container_cache \
  -v /home/mirko/jenkins_host_home:/jenkins_container_workspace \
  mirkoth/flutter_rust_env:latest \
  /bin/bash
```

---

# CI Workflow

GitHub → Jenkins (container) → flutter_rust_env (build container)

```
Azure VM
 └─ docker build flutter_rust_env
 └─ docker push flutter_rust_env

Local PC (WSL)
 └─ docker pull flutter_rust_env
 └─ Jenkins runs locally
 └─ Jenkins runs pipeline
 └─ Jenkins launches isolated build container
 └─ Build container compiles & signs app
```

---

# CORE CONCEPTS (IMPORTANT)

## 1️⃣ Workspace (Dynamic / Ephemeral)

- Jenkins workspaces are DYNAMIC and EPHEMERAL  
  (Flutter_Docker_Pipeline, Flutter_Docker_Pipeline@2, @3, …)
- Workspace contains:
  - Source code
  - Build outputs
  - Temporary artifacts
- Workspace may be deleted at any time

Workspace path example:

```
/var/jenkins_home/workspace/<job-name>[@N]
```

This is bind-mounted into the build container as:

```
/sudoku_app
```

---

## 2️⃣ Container Cache (Persistent)

Persistent cache mount from host:

```
/home/mirko/jenkins_host_cache
```

Mounted inside build container as:

```
/jenkins_container_cache
```

Inside container:

```
HOME=/jenkins_container_cache/.home
GRADLE_USER_HOME=/jenkins_container_cache/.gradle
PUB_CACHE=/jenkins_container_cache/.pub-cache
CARGO_HOME=/jenkins_container_cache/.cargo
```

Build caches MUST be stable and MUST NOT live under the Jenkins workspace.

---

## 3️⃣ Toolchains Are Read-Only

Inside the build container:

- Flutter SDK
- Rust toolchain
- Android SDK

are treated as IMMUTABLE.

The pipeline verifies:

- Toolchains are NOT writable
- Flutter SDK cannot be modified
- Builds are reproducible

---

# Clean Strategy (Pipeline Controlled)

The pipeline supports:

- LIGHT_CLEAN → cleans only workspace build artifacts
- DEEP_CLEAN → clears persistent dependency caches

Workspace = disposable  
Cache = persistent  

NEVER store persistent caches under workspace.

---

# Volumes & Bind Mounts

```
-v $WORKSPACE:/sudoku_app
-v /home/mirko/jenkins_host_cache:/jenkins_container_cache
```

Docker bind mount syntax:

```bash
docker run -v <host-path>:<container-path>[:opts]
```

---

# CI Pipeline Stages (High Level)

The Jenkinsfile performs:

1. Infrastructure validation
2. CI self-test (toolchain integrity checks)
3. Repository validation
4. Static analysis (parallel stages)
5. Clean strategy (light or deep)
6. Rust FFI build
7. Flutter materialization
8. APK / AAB build
9. Signing injection
10. Artifact archiving
11. AAB validation
12. Integration tests
13. Documentation generation (PlantUML)

---

# DIFFERENT EXECUTION CONTEXTS

## 1️⃣ Host (WSL2 / Linux)

- Owns Docker daemon
- Owns persistent volumes
- Owns jenkins_host_cache
- Owns jenkins_host_home

## 2️⃣ Jenkins Container (Runtime)

- Runs Jenkins
- Performs Git checkout into dynamic workspaces
- Orchestrates pipeline stages
- Launches build container

## 3️⃣ Flutter Build Container

- Stateless
- Receives source code via bind mount
- Uses host-mounted persistent caches
- Performs compilation & signing
- Enforces toolchain immutability

---

# SUMMARY (Golden CI Rule)

Workspace  = dynamic, disposable sandbox  
Container Cache = stable, persistent dependency storage  
Toolchains = immutable  

Source code is bind-mounted into the build container.  
Build containers are disposable.  
Reproducibility and immutability are enforced by the pipeline.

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

| ID | Value |
|----|-------|
| KEYSTORE_PASSWORD | your keystore password |
| KEY_PASSWORD | your key password |
| KEY_ALIAS | upload |