---
# RUN THE JENKINS CONTAINER — STEP 1/4


Prepare HOST directories (persistent):

```bash
sudo mkdir -p /home/mirko/jenkins_host_home
sudo chown -R 2000:2000 /home/mirko/jenkins_host_home
sudo chmod -R 770 /home/mirko/jenkins_host_home

sudo mkdir -p /home/mirko/jenkins_host_cache
sudo chown -R 2000:2000 /home/mirko/jenkins_host_cache
sudo chmod -R 770 /home/mirko/jenkins_host_cache
```

Start the Jenkins Docker container via your `compose.yaml`:

```bash
docker compose up -d --build
docker compose up -d --build --pull=never
docker compose down
docker compose logs -f
docker compose ps
```

Check ownership and permissions:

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

**IMPORTANT**:

- Source code lives in Jenkins workspace at runtime
- Source code is NOT baked into any container image
- Build containers receive source code via bind mount

---

# RUN THE FLUTTER CONTAINER — DEBUGGING ONLY

```bash
docker run -it --rm -v \
  -v /home/mirko/jenkins_host_cache:/var/jenkins_home/workspace/Flutter_Docker_Pipeline/jenkins_container_cache \
  -v /home/mirko/jenkins_host_home:/var/jenkins_home/workspace/Flutter_Docker_Pipeline \
  mirkoth/flutter_rust_env:latest /bin/bash
```

```bash
docker run -it -v \
  -v /home/mirko/jenkins_host_cache:/var/jenkins_home/workspace/Flutter_Docker_Pipeline/jenkins_container_cache \
  -v /home/mirko/jenkins_host_home:/var/jenkins_home/workspace/Flutter_Docker_Pipeline \
  mirkoth/flutter_rust_env:latest /bin/bash
```

---

# CI Workflow: GitHub → Jenkins (container) → flutter_rust_env (build container)

```
Azure VM
 └─ docker build flutter_rust_env
 └─ docker push flutter_rust_env (Docker Hub)

Local PC (WSL)
 └─ docker pull flutter_rust_env
 └─ Jenkins runs locally
 └─ Builds & deploys app
```

---

# CORE CONCEPTS (IMPORTANT)

- Jenkins workspaces are **DYNAMIC** and **EPHEMERAL**  
  (Flutter_Docker_Pipeline, Flutter_Docker_Pipeline@2, @3, …)
- Build caches (Gradle / Pub / Cargo) **MUST BE STABLE**  
  and **MUST NOT live under the Jenkins workspace**
- Workspace = source code + build outputs (throw-away)
- Container HOME / CACHE = persistent caches

---

# Workspace Bind Mount
Jenkins pulls your app from GitHub into its workspace:

```
/var/jenkins_home/workspace/<job-name>[@N]
```

This workspace is bind-mounted READ/WRITE into the build container:

```
-v $FLUTTER_CONTAINER_WORKSPACE:/sudoku_app
```

```
+---------------------------+
| Jenkins (Docker container)|
|  - UI / pipelines         |
|  - Job config             |
|  - Dynamic workspace      |
|    (/var/jenkins_home/    |
|     workspace/<job>@N)    |
+-------------+-------------+
              |
              | docker run
              v
+---------------------------+
| Flutter Build Container   |
|  flutter_rust_env         |
|  - Flutter SDK            |
|  - Rust toolchain         |
|  - Android SDK / Gradle   |
|  - Builds APKs / Rust libs|
|                           |
|  /sudoku_app              | ← bind-mounted from Jenkins workspace ($WORKSPACE)
|     ├── build/                  |  ← Flutter ephemeral build output
|     ├── android/build/          |  ← Flutter ephemeral Android build output
|     ├── .gradle/                |  ← ephemeral Gradle dirs (container-only)
|     ├── android/.gradle/        |  ← ephemeral Gradle dirs (container-only)
|     ├── rust/rust_lib/target/   |  ← Rust ephemeral build output
|     └── scripts/                |  ← repo scripts
|          ├── run_integration_test.sh
|          └── generate_PlantUML_PDF.ps1
|
|  /home/jenkins              ← host-mounted persistent caches
|    ├── .gradle              ← mapped from JENKINS_HOST_CACHE/gradle
|    ├── .pub-cache           ← mapped from JENKINS_HOST_CACHE/pub
|    └── .cargo               ← mapped from JENKINS_HOST_CACHE/cargo
+---------------------------+
```

### Key Flow Notes

1. **Workspace mount**:
   - Host `jenkins_host_home/job@N` → Jenkins `/var/jenkins_home/workspace/job@N` → Flutter `/sudoku_app`
   - Contains `git_checkout/`, build dirs, `.gradle/`, artifacts folder.

2. **Cache mount**:
   - Host `jenkins_host_cache` → Flutter `/jenkins_container_cache`
   - Holds `.gradle`, `.pub-cache`, `flutter` cache.

3. **Toolchains**:
   - Flutter, Rust, Android SDK/NDK → read-only in container (`/opt/...`)
   - Ensures builds are reproducible and isolated.

4. **Artifacts**:
   - Flutter build outputs (`APK/AAB`) copied to `/sudoku_app/artifacts/` (bind-mounted to host if needed).


---

# Host / Container Mapping

```
Host (WSL2 / Linux)
├── jenkins_host_home  ← Jenkins workspace host mount
├── jenkins_host_cache
│     ├── gradle  → /home/jenkins/.gradle
│     ├── pub     → /home/jenkins/.pub-cache
│     └── cargo   → /home/jenkins/.cargo
└── Docker daemon
      └── /var/run/docker.sock
      │
      └── Jenkins container
          └── /var/jenkins_home/workspace/job@N  ← ephemeral source code
              │
              └── docker run → flutter_rust_env
                  ├── /sudoku_app               ← bind-mounted workspace
                  ├── /home/jenkins/.gradle     ← persistent host cache
                  ├── /home/jenkins/.pub-cache
                  └── /home/jenkins/.cargo
```

---

# Flutter Container Layout

```
Container (Flutter)
┌─────────────────────────────┐
│ ${FLUTTER_CONTAINER_WORKSPACE}       <- mounted from host /${JOB_NAME}
│  ├── git_checkout/
│  ├── build/
│  ├── android/build/
│  ├── .gradle/
│  └── artifacts/
│
│ ${FLUTTER_CONTAINER_CACHE}           <- mounted from host jenkins_host_cache
│  ├── .home/
│  ├── .pub-cache
│  ├── .gradle
│  ├── flutter/
│  └── rust/
│
│ ${FLUTTER_ROOT}              <- read-only Flutter SDK
│ ${RUSTUP_HOME}, ${CARGO_HOME} <- read-only Rust toolchain
│ ${ANDROID_SDK_ROOT}           <- read-only Android SDK/NDK
└─────────────────────────────┘
```

---
**Volumes & Bind Mounts in docker run**:

```bash
 -v $WORKSPACE:/sudoku_app                   ← Jenkins workspace → build container
 -v /home/mirko/jenkins_host_cache/gradle:/home/jenkins/.gradle
 -v /home/mirko/jenkins_host_cache/pub:/home/jenkins/.pub-cache
 -v /home/mirko/jenkins_host_cache/cargo:/home/jenkins/.cargo
```


---
**Key Rules**:

1. Workspace (FLUTTER_CONTAINER_WORKSPACE) = ephemeral → safe to delete after build  
2. Cache (FLUTTER_CONTAINER_CACHE / host-mounted) = persistent → survives builds  
3. NEVER store caches under ephemeral workspace  
4. Source code is bind-mounted into build container → reproducible, isolated builds  
5. Toolchains are read-only inside container

---
**Build artifacts**:
Jenkins archives artifacts from the workspace into:
```bash
/var/jenkins_home/jobs/<job-name>/builds/<build-id>/archive/
```
The workspace itself may be deleted or recreated at any time
---


# Persist Jenkins data on the host machine:

```bash
  -v /home/mirko/jenkins_host_home:/var/jenkins_home
```

Persist build caches on the host machine (IMPORTANT):
```bash
   -v /home/mirko/jenkins_host_cache/gradle:/home/jenkins/.gradle
   -v /home/mirko/jenkins_host_cache/pub:/home/jenkins/.pub-cache
   -v /home/mirko/jenkins_host_cache/cargo:/home/jenkins/.cargo
```
🚨 CACHES MUST NOT BE MOUNTED UNDER $FLUTTER_CONTAINER_WORKSPACE


---
# Docker bind mount syntax:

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

```bash
 -w /sudoku_app
Sets the working directory inside the container
 (equivalent to: cd /sudoku_app)

-d	                                            Run in background
--name jenkins_container_sudoku	                    Name the container
-p 8080:8080	                                    Jenkins web UI
-p 50000:50000	                                    Jenkins agents
-v …:/var/jenkins_home	                            Persist Jenkins data
-v …:/FLUTTER_CONTAINER_WORKSPACE	            Persist Jenkins build data
-v /var/run/docker.sock:/var/run/docker.sock	    Let Jenkins control Docker
jenkins_container_sudoku:lts	                    Jenkins image
```
**SUMMARY (Golden CI Rule)**:

Workspace  = dynamic, disposable sandbox
Home dir   = stable, persistent caches

NEVER store caches under $FLUTTER_CONTAINER_WORKSPACE

```
 ┌──────────────────────────────┐
 │ Jenkins IMAGE                │  ← static
 │  - Jenkins                   │
 │  - Plugins                   │
 └──────────────┬───────────────┘
                 │ container start
                ▼
 ┌──────────────────────────────┐
 │ Jenkins CONTAINER (runtime)  │  ← mutable
 │                              │
 │ /var/jenkins_home  (volume)  │
 │   └── workspace/             │
 │       └── job@N/             │    
 │           └── source code    │  ← checked out here
 └──────────────┬───────────────┘
                │ docker run
                ▼
  ┌──────────────────────────────┐
  │ Build container              │
  │  flutter_rust_env            │
  │                              │
  │ /sudoku_app  ← bind mount    │
  │   (same files)               │
  └──────────────────────────────┘
```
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


# Host → Jenkins → Build Container Mapping
```
Host (WSL2 / Linux)
├── jenkins_host_home       ← Jenkins data (persistent)
├── jenkins_host_cache           ← Gradle / Pub / Cargo caches
│
└── Docker daemon
    │
    └── Jenkins container
          └── /var/jenkins_home/workspace/job@N  ← ephemeral source code
              │
             └── docker run → flutter_rust_env
                  ├── /sudoku_app               ← bind-mounted workspace
                  ├── /home/jenkins/.gradle     ← persistent host cache
                  ├── /home/jenkins/.pub-cache  ← persistent host cache
                  └── /home/jenkins/.cargo      ← persistent host cache
```
---

# Container (Flutter)

```
 ┌─────────────────────────────┐
 │ ${FLUTTER_CONTAINER_WORKSPACE}       <- mounted from host /${JOB_NAME}
 │  ├── git_checkout/           <- cloned repo
 │  ├── build/                 <- ephemeral Flutter build output
 │  ├── android/build/         <- ephemeral Android build output
 │  ├── .gradle/               <- ephemeral Gradle output (job local)
 │  └── artifacts/             <- mounted to host artifacts/
 │
 │ ${FLUTTER_CONTAINER_CACHE}           <- mounted from host jenkins_host_cache
 │  ├── .home/                 <- container HOME directory (ephemeral)
 │  ├── .pub-cache             <- Dart/Flutter cache
 │  ├── .gradle                <- Gradle cache
 │  ├── flutter/               <- Flutter engine cache
 │  └── rust/                  <- Rust build cache
 │
 │ ${FLUTTER_ROOT}              <- read-only Flutter SDK
 │ ${RUSTUP_HOME}, ${CARGO_HOME} <- read-only Rust toolchain
 │ ${ANDROID_SDK_ROOT}           <- read-only Android SDK/NDK
 └─────────────────────────────┘
```

**Key Rules**
1) Workspace (FLUTTER_CONTAINER_WORKSPACE) = ephemeral → safe to delete after build
2) Cache (FLUTTER_CONTAINER_CACHE / host-mounted) = persistent → survives builds
3) NEVER store caches under ephemeral workspace
4) Source code is bind-mounted into build container → reproducible, isolated builds
5) Toolchains are read-only inside container

---
# Summary

```text
Host (WSL2 / Linux)
┌───────────────────────────────────────────────┐
│ jenkins_host_home        ← ephemeral workspace│
│ └─ job@N                                      │
│    └─ source code (bind-mounted)              │
│                                               │
│ jenkins_host_cache       ← persistent caches  │
│ ├─ gradle  → /jenkins_container_cache/.gradle │
│ ├─ pub     → /jenkins_container_cache/.pub-cache
│ └─ flutter → /jenkins_container_cache/flutter │
└───────────────────────────────────────────────┘
                 │ docker run
                 ▼
Jenkins Container (/var/jenkins_home)
┌───────────────────────────────────────────────┐
│ /var/jenkins_home/workspace/job@N             │
│  └─ ephemeral source code                     │
│      ├─ git_checkout/                         │
│      │   ├─ android/                          │
│      │   ├─ rust/rust_lib/                    │
│      │   └─ scripts/                          │
│      ├─ build/                                │
│      ├─ android/build/                        │
│      ├─ .gradle/                              │
│      ├─ android/.gradle/                      │
│      └─ artifacts/                            │
└───────────────────────────────────────────────┘
                 │ docker run
                 ▼
Flutter Build Container (flutter_rust_env)
┌───────────────────────────────────────────────┐
│ /sudoku_app (FLUTTER_CONTAINER_WORKSPACE)     │
│  ├─ git_checkout/                             │
│  │   ├─ android/                              │
│  │   ├─ rust/rust_lib/                        │
│  │   └─ scripts/                              │
│  ├─ build/                                    │
│  ├─ android/build/                            │
│  ├─ .gradle/                                  │
│  └─ artifacts/                                │
│                                               │
│ /jenkins_container_cache (FLUTTER_CONTAINER_CACHE)
│  ├─ .gradle
│  ├─ .pub-cache
│  └─ flutter
│                                               │
│ /opt/flutter       ← read-only Flutter SDK
│ /opt/rust/rustup   ← read-only Rust toolchain
│ /opt/rust/cargo    ← read-only Rust binaries
│ /opt/android/sdk   ← read-only Android SDK/NDK
└───────────────────────────────────────────────┘

```


---

# 🔐 Store Secrets in Jenkins

Go to:

```
Manage Jenkins → Credentials → Global
```

Create:

1️⃣ **Secret File**  
- Kind: Secret file  
- ID: KEYSTORE_FILE  
- Upload your upload-keystore.jks  

2️⃣ **Secret Text (3 entries)**

| ID | Value |
|----|-------|
| KEYSTORE_PASSWORD | your keystore password |
| KEY_PASSWORD     | your key password |
| KEY_ALIAS        | upload |

---

#  Integrate RUST libraries / backend into the ABB/APK build

```text

Make sure that *.so rust build artefacts are located in required folder.
Otherwise, they might not be linked to the frontend.

android/app/src/main/jniLibs/
 ├── arm64-v8a/
 │   └── librust_backend.so
 └── armeabi-v7a/
     └── librust_backend.so
```