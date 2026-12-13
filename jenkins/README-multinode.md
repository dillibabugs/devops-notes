# Jenkins 10-Node Multi-Environment Agent Pipelines (`README.md`)

A complete, end-to-end guide to installing **Jenkins LTS with Java 25 on Ubuntu**, connecting **10 dedicated Ubuntu agent servers across 5 environments** (`sandbox`, `dev`, `stage`, `prod1`, `prod2`), setting up the sample repository (`https://github.com/dillibabugs/jenkinsmultinode.git`), and running **5 multi-node Declarative Pipelines**—without Maven or external build tools.

---

## Table of Contents
1. [Architecture Overview: 1 Controller + 10 Agent Servers](#1-architecture-overview-1-controller--10-agent-servers)
2. [Repository Code Setup (`jenkinsmultinode`)](#2-repository-code-setup-jenkinsmultinode)
3. [Server Setup: Ubuntu + Java 25 + Jenkins LTS](#3-server-setup-ubuntu--java-25--jenkins-lts)
4. [Jenkins Plugins, SSH Credentials & Global Settings](#4-jenkins-plugins-ssh-credentials--global-settings)
5. [Registering All 10 Agent Nodes in Jenkins](#5-registering-all-10-agent-nodes-in-jenkins)
6. [Five Multi-Node Agent Pipeline Examples](#6-five-multi-node-agent-pipeline-examples)
7. [Step-by-Step: Creating & Configuring the Pipeline Job](#7-step-by-step-creating--configuring-the-pipeline-job)
8. [Troubleshooting Guide](#8-troubleshooting-guide)

---

## 1. Architecture Overview: 1 Controller + 10 Agent Servers

In distributed Jenkins architectures, the **Controller** manages job scheduling, security, and the web UI, while **10 Ubuntu Agent Nodes** execute build, test, and deployment stages across **5 isolated environment tiers**:

| Environment Tier | Server Count | Node Names in Jenkins | Environment Label | Server-Specific Labels | Purpose |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Sandbox** | 2 | `sandbox-node-01`, `sandbox-node-02` | `sandbox` | `sandbox-1`, `sandbox-2` | Fast syntax checks and smoke runs |
| **Development** | 2 | `dev-node-01`, `dev-node-02` | `dev` | `dev-1`, `dev-2` | Unit test execution and artifact packaging |
| **Staging** | 2 | `stage-node-01`, `stage-node-02` | `stage` | `stage-1`, `stage-2` | Pre-production integration and verification |
| **Production 1** | 2 | `prod1-node-01`, `prod1-node-02` | `prod1` | `prod1-1`, `prod1-2` | Primary production cluster (Region 1 / Active) |
| **Production 2** | 2 | `prod2-node-01`, `prod2-node-02` | `prod2` | `prod2-1`, `prod2-2` | Secondary production cluster (Region 2 / DR) |

### Why Assign Both an Environment Label and a Server-Specific Label?
* **Shared Environment Label (`prod1`):** Assigning `prod1` to both servers lets Jenkins automatically load-balance a stage onto whichever `prod1` node has a free executor (`agent { label 'prod1' }`).
* **Unique Server Labels (`prod1-1`, `prod1-2`):** Assigning unique labels lets you deploy to **both servers simultaneously** inside a `parallel` block so every node in the cluster receives the release.

---

## 2. Repository Code Setup (`jenkinsmultinode`)

Create the repository `https://github.com/dillibabugs/jenkinsmultinode.git` with the following **4 files**. All scripts rely strictly on Python 3's standard library and built-in Ubuntu utilities (`bash`, `tar`, `sha256sum`), requiring zero `pip` packages or external build tools.

### Directory Layout
```text
jenkinsmultinode/
├── README.md
├── app/
│   └── service.py
├── tests/
│   └── test_service.py
└── scripts/
    ├── package.sh
    └── deploy.sh
```

### File 1: `app/service.py`
```python
#!/usr/bin/env python3
"""Lightweight multi-environment deployment & health-check utility."""

import datetime
import json
import os
import platform
import socket
import sys


def get_runtime_info(env_name: str, region: str = "default") -> dict:
    """Collect host, environment, and build metadata."""
    return {
        "service": "order-processor-service",
        "version": os.getenv("APP_VERSION", "1.0.0"),
        "environment": env_name,
        "region": region,
        "hostname": socket.gethostname(),
        "os": f"{platform.system()} {platform.release()}",
        "python_version": platform.python_version(),
        "build_number": os.getenv("BUILD_NUMBER", "local"),
        "jenkins_node": os.getenv("NODE_NAME", "local-node"),
        "timestamp_utc": datetime.datetime.now(datetime.timezone.utc).isoformat(),
        "status": "HEALTHY",
    }


def validate_config(env_name: str) -> bool:
    """Validate that the environment name is one of the 5 allowed tiers."""
    allowed_envs = {"sandbox", "dev", "stage", "prod1", "prod2"}
    if env_name not in allowed_envs:
        raise ValueError(
            f"Invalid environment '{env_name}'. Allowed: {sorted(allowed_envs)}"
        )
    return True


def main() -> int:
    env_name = sys.argv[1] if len(sys.argv) > 1 else os.getenv("TARGET_ENV", "sandbox")
    region = sys.argv[2] if len(sys.argv) > 2 else os.getenv("TARGET_REGION", "primary")

    validate_config(env_name)
    info = get_runtime_info(env_name=env_name, region=region)
    print(json.dumps(info, indent=2))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### File 2: `tests/test_service.py`
```python
#!/usr/bin/env python3
"""Standard-library unittest suite (requires zero external pip packages)."""

import unittest
from app.service import get_runtime_info, validate_config


class TestService(unittest.TestCase):
    def test_allowed_environments(self):
        for env in ["sandbox", "dev", "stage", "prod1", "prod2"]:
            self.assertTrue(validate_config(env))

    def test_invalid_environment_raises_error(self):
        with self.assertRaises(ValueError):
            validate_config("unknown-env")

    def test_runtime_info_payload(self):
        payload = get_runtime_info(env_name="prod1", region="us-east")
        self.assertEqual(payload["environment"], "prod1")
        self.assertEqual(payload["region"], "us-east")
        self.assertEqual(payload["status"], "HEALTHY")
        self.assertIn("hostname", payload)
        self.assertIn("timestamp_utc", payload)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

### File 3: `scripts/package.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail

VERSION="${1:-1.0.0}"
DIST_DIR="dist"
ARCHIVE_NAME="order-processor-${VERSION}.tar.gz"

echo "=== [Package] Creating release bundle: ${ARCHIVE_NAME} ==="
rm -rf "${DIST_DIR}"
mkdir -p "${DIST_DIR}"

tar -czf "${DIST_DIR}/${ARCHIVE_NAME}" app/ scripts/ README.md 2>/dev/null || tar -czf "${DIST_DIR}/${ARCHIVE_NAME}" app/ scripts/
sha256sum "${DIST_DIR}/${ARCHIVE_NAME}" > "${DIST_DIR}/${ARCHIVE_NAME}.sha256"

echo "=== [Package] Created ${DIST_DIR}/${ARCHIVE_NAME} ==="
cat "${DIST_DIR}/${ARCHIVE_NAME}.sha256"
```

### File 4: `scripts/deploy.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail

ENV_NAME="${1:?Usage: deploy.sh <sandbox|dev|stage|prod1|prod2> [region]}"
REGION="${2:-default}"
ARCHIVE_FILE=$(ls dist/order-processor-*.tar.gz | head -n 1)
DEPLOY_ROOT="/tmp/jenkins-deployments/${ENV_NAME}"

echo "=== [Deploy] Host: $(hostname) | Env: ${ENV_NAME} | Region: ${REGION} ==="
sha256sum -c "${ARCHIVE_FILE}.sha256"

mkdir -p "${DEPLOY_ROOT}/current"
tar -xzf "${ARCHIVE_FILE}" -C "${DEPLOY_ROOT}/current"

PYTHONPATH="${DEPLOY_ROOT}/current" python3 "${DEPLOY_ROOT}/current/app/service.py" "${ENV_NAME}" "${REGION}" > "${DEPLOY_ROOT}/current/health.json"
echo "=== [Deploy] Verification Output ==="
cat "${DEPLOY_ROOT}/current/health.json"
```

### Dry-Run & Push Commands
```bash
mkdir -p jenkinsmultinode/app jenkinsmultinode/tests jenkinsmultinode/scripts
cd jenkinsmultinode

# After saving the 4 files above, set executable permissions and run a local dry run:
chmod +x scripts/package.sh scripts/deploy.sh
PYTHONPATH=. python3 -m unittest discover -s tests -v
./scripts/package.sh 1.0.0
./scripts/deploy.sh sandbox local-test

# Push to GitHub:
git init -b main
git add .
git commit -m "Initial commit: multi-node Jenkins demo app and deployment scripts"
git remote add origin [https://github.com/dillibabugs/jenkinsmultinode.git](https://github.com/dillibabugs/jenkinsmultinode.git)
git push -u origin main
```

---

## 3. Server Setup: Ubuntu + Java 25 + Jenkins LTS

### A. Install Java 25 & Base Utilities on the Jenkins Controller (Ubuntu)
Run the following commands on the **Jenkins Controller** server:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y fontconfig wget curl git tar python3

# Add Adoptium (Eclipse Temurin) repository and install Java 25
wget -qO - [https://packages.adoptium.net/artifactory/api/gpg/key/public](https://packages.adoptium.net/artifactory/api/gpg/key/public) | sudo gpg --dearmor -o /etc/apt/keyrings/adoptium.gpg
echo "deb [signed-by=/etc/apt/keyrings/adoptium.gpg] [https://packages.adoptium.net/artifactory/deb](https://packages.adoptium.net/artifactory/deb) $(awk -F= '/^VERSION_CODENAME/{print$2}' /etc/os-release) main" | sudo tee /etc/apt/sources.list.d/adoptium.list
sudo apt update
sudo apt install -y temurin-25-jdk

# Confirm Java 25 is installed
java -version
```

### B. Install Jenkins LTS on the Controller (Ubuntu)
```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  [https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key](https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key)
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  [https://pkg.jenkins.io/debian-stable](https://pkg.jenkins.io/debian-stable) binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins
```
1. Open `http://<CONTROLLER-IP>:8080` in your browser.
2. Retrieve the initial unlock password:
   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```
3. Select **Install suggested plugins** and create your primary `admin` account.

### C. Prepare All 10 Ubuntu Agent Servers
Run the following setup on **each of the 10 agent servers** (`sandbox-node-01` through `prod2-node-02`):

```bash
sudo apt update && sudo apt install -y fontconfig wget curl git tar python3

# Install Java 25 on every agent (must match controller Java version)
wget -qO - [https://packages.adoptium.net/artifactory/api/gpg/key/public](https://packages.adoptium.net/artifactory/api/gpg/key/public) | sudo gpg --dearmor -o /etc/apt/keyrings/adoptium.gpg
echo "deb [signed-by=/etc/apt/keyrings/adoptium.gpg] [https://packages.adoptium.net/artifactory/deb](https://packages.adoptium.net/artifactory/deb) $(awk -F= '/^VERSION_CODENAME/{print$2}' /etc/os-release) main" | sudo tee /etc/apt/sources.list.d/adoptium.list
sudo apt update && sudo apt install -y temurin-25-jdk

# Create dedicated jenkins user and workspace directory
sudo useradd -m -s /bin/bash jenkins
sudo mkdir -p /home/jenkins/agent /home/jenkins/.ssh
sudo chown -R jenkins:jenkins /home/jenkins
sudo chmod 700 /home/jenkins/.ssh
```

### D. Configure Passwordless SSH from Controller to All 10 Agents
1. On the **Jenkins Controller**, generate an Ed25519 SSH key pair for the `jenkins` service user:
   ```bash
   sudo -u jenkins ssh-keygen -t ed25519 -C "jenkins-controller" -f /var/lib/jenkins/.ssh/id_ed25519 -N ""
   sudo cat /var/lib/jenkins/.ssh/id_ed25519.pub
   ```
2. On **each of the 10 agent servers**, append the controller's public key to `/home/jenkins/.ssh/authorized_keys`:
   ```bash
   echo "<PASTE_PUBLIC_KEY_HERE>" | sudo tee -a /home/jenkins/.ssh/authorized_keys
   sudo chmod 600 /home/jenkins/.ssh/authorized_keys
   sudo chown jenkins:jenkins /home/jenkins/.ssh/authorized_keys
   ```
3. From the **Jenkins Controller**, test SSH to each agent once so the host fingerprint is saved to `known_hosts`:
   ```bash
   sudo -u jenkins ssh -i /var/lib/jenkins/.ssh/id_ed25519 jenkins@<AGENT_IP> "java -version"
   ```

---

## 4. Jenkins Plugins, SSH Credentials & Global Settings

### A. Required & Recommended Jenkins Plugins
Navigate to **Manage Jenkins** → **Plugins** → **Installed plugins** (install any missing ones from **Available plugins** and restart Jenkins):

1. **Pipeline (`workflow-aggregator`)** *(Required)*: Core engine for Declarative `Jenkinsfile`, `parallel`, `stash`, and `unstash`.
2. **Pipeline: Stage View (`pipeline-stage-view`)** *(Required)*: Renders stage-by-stage progress boxes and timing metrics.
3. **Pipeline: Input Step (`pipeline-input-step`)** *(Required)*: Provides the interactive `input` step for manual approval gates before `prod1` and `prod2`.
4. **Git plugin (`git`)** *(Required)*: Enables cloning `https://github.com/dillibabugs/jenkinsmultinode.git`.
5. **SSH Build Agents plugin (`ssh-slaves`)** *(Required)*: Allows Jenkins to launch `remoting.jar` over SSH on all 10 Ubuntu VMs.
6. **Timestamper (`timestamper`)** *(Recommended)*: Prepends timestamps to every console log line across nodes.
7. **Workspace Cleanup Plugin (`ws-cleanup`)** *(Recommended)*: Enables `cleanWs()` to purge temporary files between runs.

### B. Global Tool Configuration
* **No Maven, Gradle, or NodeJS global tools are needed.**
* Verify **Manage Jenkins** → **Tools** → **Git installations** has default `git` configured (pointing to `git` in the system `PATH`).

### C. Add SSH Private Key Credentials in Jenkins
1. Go to **Manage Jenkins** → **Credentials** → **System** → **Global credentials (unrestricted)** → **Add Credentials**.
2. Configure the credential fields:
   * **Kind:** `SSH Username with private key`
   * **Scope:** `Global`
   * **ID:** `jenkins-agent-ssh-key`
   * **Description:** `SSH key for 10-node Ubuntu Jenkins agents`
   * **Username:** `jenkins`
   * **Private Key:** Select **Enter directly** → click **Add** → paste the output of `sudo cat /var/lib/jenkins/.ssh/id_ed25519` from the controller.
3. Click **Create**.

### D. Controller Security Setting (Recommended)
1. Go to **Manage Jenkins** → **Nodes** → **Built-In Node** → **Configure**.
2. Set **Number of executors** to `0` so the controller focuses purely on orchestration and all workloads run on your 10 agent servers. *(If practicing on a single VM without 10 separate servers, see Section 5B below.)*

---

## 5. Registering All 10 Agent Nodes in Jenkins

### A. Production 10-Node Registration Steps
Go to **Manage Jenkins** → **Nodes** → **New Node** and repeat for each of the **10 servers** using the table below:

1. Enter the **Node name**, select **Permanent Agent**, and click **Create**.
2. Set **Number of executors** to `2`.
3. Set **Remote root directory** to `/home/jenkins/agent`.
4. Enter the exact **Labels** from the table below.
5. Set **Usage** to **Only build jobs with label expressions matching this node** *(prevents `agent any` jobs from accidentally landing on `prod1` or `prod2`)*.
6. Set **Launch method** to **Launch agents via SSH**:
   * **Host:** `<Server_IP_Address>`
   * **Credentials:** `jenkins-agent-ssh-key`
   * **Host Key Verification Strategy:** `Known hosts file Verification Strategy`
7. Click **Save** and confirm every node shows **Online** (no red X) in **Manage Jenkins** → **Nodes**.

| # | Node Name | Exact Labels to Enter |
| :---: | :--- | :--- |
| 1 | `sandbox-node-01` | `sandbox sandbox-1 linux ubuntu` |
| 2 | `sandbox-node-02` | `sandbox sandbox-2 linux ubuntu` |
| 3 | `dev-node-01` | `dev dev-1 linux ubuntu` |
| 4 | `dev-node-02` | `dev dev-2 linux ubuntu` |
| 5 | `stage-node-01` | `stage stage-1 linux ubuntu` |
| 6 | `stage-node-02` | `stage stage-2 linux ubuntu` |
| 7 | `prod1-node-01` | `prod1 prod1-1 linux ubuntu` |
| 8 | `prod1-node-02` | `prod1 prod1-2 linux ubuntu` |
| 9 | `prod2-node-01` | `prod2 prod2-1 linux ubuntu` |
| 10 | `prod2-node-02` | `prod2 prod2-2 linux ubuntu` |

### B. Single-Machine Lab Mode (Testing All 5 Pipelines Without 10 VMs)
If you want to run all 5 pipelines on a single learning VM before provisioning 10 servers:
1. Go to **Manage Jenkins** → **Nodes** → **Built-In Node** → **Configure**.
2. Set **Number of executors** to `4`.
3. Paste all environment and server labels into **Labels**:
   ```text
   sandbox sandbox-1 sandbox-2 dev dev-1 dev-2 stage stage-1 stage-2 prod1 prod1-1 prod1-2 prod2 prod2-1 prod2-2
   ```
4. Click **Save**.

---

## 6. Five Multi-Node Agent Pipeline Examples

> **How Files Move Across Different Servers (`stash` & `unstash`):**  
> Because each agent server has its own separate disk (`/home/jenkins/agent/workspace/...`), files created on `dev-node-01` do not automatically exist on `prod1-node-01`. Jenkins `stash` saves build outputs on the controller, and `unstash` extracts them onto whichever target node runs the next stage.

---

### Example 1: 2-Server Pipeline (`Sandbox` → `Dev` with Artifact Stashing)
**Purpose:** Performs fast syntax validation on any available `sandbox` server (`sandbox-node-01` or `sandbox-node-02`), then transfers the verified code to a `dev` server (`dev-node-01` or `dev-node-02`) to execute unit tests and build the `.tar.gz` bundle.

```groovy
pipeline {
    agent none

    environment {
        APP_VERSION = "1.0.${BUILD_NUMBER}"
    }

    stages {
        stage('1. Sandbox — Checkout & Syntax Check') {
            agent {
                label 'sandbox'
            }
            steps {
                git branch: 'main', url: '[https://github.com/dillibabugs/jenkinsmultinode.git](https://github.com/dillibabugs/jenkinsmultinode.git)'
                sh '''
                  echo "Running on Sandbox Node: ${NODE_NAME}"
                  python3 -m py_compile app/service.py tests/test_service.py
                  chmod +x scripts/*.sh
                '''
                stash name: 'source-bundle', includes: 'app/**, tests/**, scripts/**'
            }
        }

        stage('2. Dev — Unit Tests & Packaging') {
            agent {
                label 'dev'
            }
            steps {
                unstash 'source-bundle'
                sh '''
                  echo "Running on Dev Node: ${NODE_NAME}"
                  PYTHONPATH=. python3 -m unittest discover -s tests -v
                  ./scripts/package.sh "${APP_VERSION}"
                '''
                stash name: 'release-package', includes: 'dist/*'
            }
        }
    }
}
```

---

### Example 2: 3-Server Sequential Promotion (`Dev` → `Stage` → `Prod1`)
**Purpose:** Tests and packages on `dev`, deploys to `stage` for pre-production verification, pauses at an executor-free approval gate (`agent none`), and deploys to `prod1`.

```groovy
pipeline {
    agent none

    environment {
        APP_VERSION = "1.0.${BUILD_NUMBER}"
    }

    stages {
        stage('1. Dev — Test & Build Release Bundle') {
            agent {
                label 'dev'
            }
            steps {
                git branch: 'main', url: '[https://github.com/dillibabugs/jenkinsmultinode.git](https://github.com/dillibabugs/jenkinsmultinode.git)'
                sh '''
                  chmod +x scripts/*.sh
                  PYTHONPATH=. python3 -m unittest discover -s tests -v
                  ./scripts/package.sh "${APP_VERSION}"
                '''
                stash name: 'release-package', includes: 'dist/*'
            }
        }

        stage('2. Stage — Pre-Production Deployment') {
            agent {
                label 'stage'
            }
            steps {
                unstash 'release-package'
                sh '''
                  chmod +x scripts/deploy.sh
                  ./scripts/deploy.sh stage ap-south-1
                '''
            }
        }

        stage('3. Approval Gate — Promote to Prod1') {
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input(
                        id: 'ApproveProd1',
                        message: 'Staging verification succeeded. Deploy to PROD1?',
                        ok: 'Deploy to Prod1'
                    )
                }
            }
        }

        stage('4. Prod1 — Production Deployment') {
            agent {
                label 'prod1'
            }
            steps {
                unstash 'release-package'
                sh '''
                  chmod +x scripts/deploy.sh
                  ./scripts/deploy.sh prod1 ap-south-1
                '''
            }
        }
    }
}
```

---

### Example 3: Parallel Cluster Deployment Across Both Nodes in a Tier (`prod1-1` & `prod1-2`)
**Purpose:** Using `agent { label 'prod1' }` only deploys to **one** of the two `prod1` servers. Using **`parallel`** with `prod1-1` and `prod1-2` deploys to **both servers in the cluster simultaneously**.

```groovy
pipeline {
    agent none

    environment {
        APP_VERSION = "1.0.${BUILD_NUMBER}"
    }

    stages {
        stage('Build & Package on Dev') {
            agent {
                label 'dev'
            }
            steps {
                git branch: 'main', url: '[https://github.com/dillibabugs/jenkinsmultinode.git](https://github.com/dillibabugs/jenkinsmultinode.git)'
                sh '''
                  chmod +x scripts/*.sh
                  PYTHONPATH=. python3 -m unittest discover -s tests -v
                  ./scripts/package.sh "${APP_VERSION}"
                '''
                stash name: 'release-package', includes: 'dist/*'
            }
        }

        stage('Deploy Simultaneously to Both Prod1 Servers') {
            parallel {
                stage('Prod1 Server 01 (prod1-1)') {
                    agent {
                        label 'prod1-1'
                    }
                    steps {
                        unstash 'release-package'
                        sh '''
                          chmod +x scripts/deploy.sh
                          ./scripts/deploy.sh prod1 primary-node-1
                        '''
                    }
                }

                stage('Prod1 Server 02 (prod1-2)') {
                    agent {
                        label 'prod1-2'
                    }
                    steps {
                        unstash 'release-package'
                        sh '''
                          chmod +x scripts/deploy.sh
                          ./scripts/deploy.sh prod1 primary-node-2
                        '''
                    }
                }
            }
        }
    }
}
```

---

### Example 4: Full 5-Environment Enterprise Pipeline (`Sandbox` → `Dev` → `Stage` → `Prod1` → `Prod2`)
**Purpose:** End-to-end promotion across **all 5 environments** (`sandbox`, `dev`, `stage`, `prod1`, `prod2`) with independent approval gates before Primary Production (`prod1`) and Secondary/DR Production (`prod2`).

```groovy
pipeline {
    agent none

    environment {
        APP_VERSION = "1.0.${BUILD_NUMBER}"
    }

    stages {
        stage('1. Sandbox — Smoke & Compile Check') {
            agent {
                label 'sandbox'
            }
            steps {
                git branch: 'main', url: '[https://github.com/dillibabugs/jenkinsmultinode.git](https://github.com/dillibabugs/jenkinsmultinode.git)'
                sh '''
                  chmod +x scripts/*.sh
                  python3 -m py_compile app/service.py tests/test_service.py
                  PYTHONPATH=. python3 app/service.py sandbox lab
                '''
                stash name: 'verified-code', includes: 'app/**, tests/**, scripts/**'
            }
        }

        stage('2. Dev — Unit Tests & Package') {
            agent {
                label 'dev'
            }
            steps {
                unstash 'verified-code'
                sh '''
                  PYTHONPATH=. python3 -m unittest discover -s tests -v
                  ./scripts/package.sh "${APP_VERSION}"
                '''
                stash name: 'release-package', includes: 'dist/*'
            }
        }

        stage('3. Stage — Integration & Health Check') {
            agent {
                label 'stage'
            }
            steps {
                unstash 'release-package'
                sh '''
                  chmod +x scripts/deploy.sh
                  ./scripts/deploy.sh stage staging-cluster
                '''
            }
        }

        stage('4. Gate — Approve Prod1 (Primary)') {
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input(
                        id: 'GateProd1',
                        message: 'Stage healthy. Approve deployment to PROD1 (Primary)?',
                        ok: 'Proceed to Prod1'
                    )
                }
            }
        }

        stage('5. Prod1 — Primary Production Release') {
            agent {
                label 'prod1'
            }
            steps {
                unstash 'release-package'
                sh '''
                  chmod +x scripts/deploy.sh
                  ./scripts/deploy.sh prod1 region-1-primary
                '''
            }
        }

        stage('6. Gate — Approve Prod2 (Secondary / DR)') {
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input(
                        id: 'GateProd2',
                        message: 'Prod1 deployment verified. Roll out to PROD2 (Secondary)?',
                        ok: 'Proceed to Prod2'
                    )
                }
            }
        }

        stage('7. Prod2 — Secondary Production Release') {
            agent {
                label 'prod2'
            }
            steps {
                unstash 'release-package'
                sh '''
                  chmod +x scripts/deploy.sh
                  ./scripts/deploy.sh prod2 region-2-secondary
                '''
            }
        }
    }
}
```

---

### Example 5: Full 10-Server Fleet Rolling Rollout (All 10 Nodes Active)
**Purpose:** Exercises **all 10 servers** in a single pipeline—running parallel checks across both `sandbox` nodes, building on `dev-1`, verifying on both `stage` nodes, and rolling out across `prod1` (`prod1-1` + `prod1-2`) followed by `prod2` (`prod2-1` + `prod2-2`).

```groovy
pipeline {
    agent none

    environment {
        APP_VERSION = "1.0.${BUILD_NUMBER}"
    }

    stages {
        stage('1. Sandbox Fleet — Parallel Validation (2 Servers)') {
            parallel {
                stage('Sandbox-01') {
                    agent { label 'sandbox-1' }
                    steps {
                        git branch: 'main', url: '[https://github.com/dillibabugs/jenkinsmultinode.git](https://github.com/dillibabugs/jenkinsmultinode.git)'
                        sh 'python3 -m py_compile app/service.py tests/test_service.py'
                    }
                }
                stage('Sandbox-02') {
                    agent { label 'sandbox-2' }
                    steps {
                        git branch: 'main', url: '[https://github.com/dillibabugs/jenkinsmultinode.git](https://github.com/dillibabugs/jenkinsmultinode.git)'
                        sh 'PYTHONPATH=. python3 app/service.py sandbox sandbox-02'
                    }
                }
            }
        }

        stage('2. Dev Fleet — Build & Package') {
            agent { label 'dev-1' }
            steps {
                git branch: 'main', url: '[https://github.com/dillibabugs/jenkinsmultinode.git](https://github.com/dillibabugs/jenkinsmultinode.git)'
                sh '''
                  chmod +x scripts/*.sh
                  PYTHONPATH=. python3 -m unittest discover -s tests -v
                  ./scripts/package.sh "${APP_VERSION}"
                '''
                stash name: 'fleet-package', includes: 'dist/*'
            }
        }

        stage('3. Stage Fleet — Parallel Pre-Prod Verification (2 Servers)') {
            parallel {
                stage('Stage-01') {
                    agent { label 'stage-1' }
                    steps {
                        unstash 'fleet-package'
                        sh 'chmod +x scripts/deploy.sh && ./scripts/deploy.sh stage stage-01'
                    }
                }
                stage('Stage-02') {
                    agent { label 'stage-2' }
                    steps {
                        unstash 'fleet-package'
                        sh 'chmod +x scripts/deploy.sh && ./scripts/deploy.sh stage stage-02'
                    }
                }
            }
        }

        stage('4. Production Fleet Approval') {
            steps {
                timeout(time: 20, unit: 'MINUTES') {
                    input(
                        id: 'FleetProdApproval',
                        message: 'Sandbox, Dev, and Stage verified. Roll out to Prod1 & Prod2 clusters?',
                        ok: 'Start Fleet Rollout'
                    )
                }
            }
        }

        stage('5. Prod1 Cluster — Parallel Rollout (2 Servers)') {
            parallel {
                stage('Prod1-01') {
                    agent { label 'prod1-1' }
                    steps {
                        unstash 'fleet-package'
                        sh 'chmod +x scripts/deploy.sh && ./scripts/deploy.sh prod1 prod1-01'
                    }
                }
                stage('Prod1-02') {
                    agent { label 'prod1-2' }
                    steps {
                        unstash 'fleet-package'
                        sh 'chmod +x scripts/deploy.sh && ./scripts/deploy.sh prod1 prod1-02'
                    }
                }
            }
        }

        stage('6. Prod2 Cluster — Parallel Rollout (2 Servers)') {
            parallel {
                stage('Prod2-01') {
                    agent { label 'prod2-1' }
                    steps {
                        unstash 'fleet-package'
                        sh 'chmod +x scripts/deploy.sh && ./scripts/deploy.sh prod2 prod2-01'
                    }
                }
                stage('Prod2-02') {
                    agent { label 'prod2-2' }
                    steps {
                        unstash 'fleet-package'
                        sh 'chmod +x scripts/deploy.sh && ./scripts/deploy.sh prod2 prod2-02'
                    }
                }
            }
        }
    }
}
```

---

## 7. Step-by-Step: Creating & Configuring the Pipeline Job

1. Open **Jenkins Dashboard** → click **New Item**.
2. Enter a descriptive job name (e.g., `10-Node-MultiEnv-Pipeline`), select **Pipeline**, and click **OK**.
3. Under **General**:
   * Check **Discard old builds** → set **Max # of builds to keep** to `20`.
   * Check **Do not allow concurrent builds** so two deployments never write to `/tmp/jenkins-deployments/<env>` simultaneously.
4. Under **Pipeline**:
   * **Option A (Direct Script):** Set **Definition** to **Pipeline script**, paste any of the **5 Pipeline Examples** from Section 6 into the **Script** box, and click **Save**.
   * **Option B (From SCM):** Commit your chosen pipeline as `Jenkinsfile` in `https://github.com/dillibabugs/jenkinsmultinode.git`, set **Definition** to **Pipeline script from SCM** → **Git**, enter the repository URL, set **Branch Specifier** to `*/main`, set **Script Path** to `Jenkinsfile`, and click **Save**.
5. Click **Build Now** from the left sidebar.
6. When a pipeline pauses at an **Approval Gate** stage, hover over that stage in **Stage View** (or open **Paused for Input** inside the build page) and click **Proceed**.

---

## 8. Troubleshooting Guide

* **`Still waiting to schedule task — Waiting for next available executor on ‘prod1-1’`:**
  * Open **Manage Jenkins** → **Nodes** and confirm that `prod1-node-01` is **Online** and `prod1-1` is listed in its **Labels** field.
* **`Permission denied (publickey)` during SSH node launch:**
  * On the target agent, verify `/home/jenkins/.ssh` permissions are `700`, `/home/jenkins/.ssh/authorized_keys` permissions are `600`, and both belong to `jenkins:jenkins`.
* **`UnsupportedClassVersionError` on agent startup:**
  * Confirm **Java 25** (`temurin-25-jdk`) is installed on both the controller and all 10 agents (`java -version` must output version `25`).
* **`ERROR: No stash found with name 'release-package'`:**
  * Ensure the preceding `stash` stage ran and completed without being skipped before the `unstash` stage executes.
* **`sha256sum: WARNING: 1 computed checksum did NOT match`:**
  * Re-run the packaging stage cleanly so `dist/order-processor-*.tar.gz` and its `.sha256` file come from the same build.
