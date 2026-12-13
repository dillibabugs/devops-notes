# Jenkins Multi-Node & Environment-Based Agent Pipelines (`README-maven-multinode-agent-pipelines.md`)

This guide explains how Jenkins **Controller–Agent (Master–Node) architecture** works, how to configure agent labels in Jenkins, and provides **4 complete, production-style Maven pipeline examples** organized by server topology and environment (`Dev`, `Test`, `Sandbox`, `Stage`, and `Prod`).

---

## 1. Core Concept: How Jenkins Agent & Node Routing Works

In Jenkins distributed builds:
* **Controller (formerly Master):** Schedules jobs, serves the UI, and orchestrates pipelines. Running heavy builds directly on the controller is discouraged in real environments.
* **Agent / Node:** A worker VM, physical machine, or container connected to the controller that actually executes build steps (`mvn package`, `mvn test`, deployments) using **Executors**.
* **Labels (`label`):** Tags assigned to nodes (such as `linux-node`, `dev-server`, `stage-server`, `prod-server`) so pipelines can route specific stages to the exact machine that has the required network access, firewall rules, or tools.

### Key `agent` Directives Used in These Pipelines
* `agent any` — Runs on any available online node with a free executor.
* `agent none` — Used at the top `pipeline` level so **no global workspace/executor is locked**; instead, every individual `stage` defines its own `agent`.
* `agent { label 'linux-node' }` — Runs strictly on an online agent tagged with `linux-node`.
* `agent { node { label 'prod-server'; customWorkspace '/opt/jenkins/prod-ws' } }` — Runs on `prod-server` using a dedicated workspace directory.

> **Crucial Workspace Rule (`stash` / `unstash` vs. Re-cloning):**  
> When Stage 1 runs on Server A and Stage 2 runs on Server B, **they do NOT share the same disk**. To give Stage 2 the code or built `.jar`/`.war` file, you must either:
> 1. Run `git` checkout again in Stage 2 (used in Example 1), **or**
> 2. Use `stash` on Server A and `unstash` on Server B so the exact compiled artifact from `target/*.jar` moves across nodes without rebuilding (used in Examples 2, 3, and 4).

---

## 2. Prerequisites, Plugins, Tools & Node Setup

### A. System Requirements (On Every Agent Node)
* **Java Development Kit (JDK):** JDK 11 or JDK 17 must be installed on the controller and every worker agent (`java -version` must work).
* **Git:** Installed on all nodes that execute `git` checkout steps.

### B. Required Jenkins Plugins
Go to **Manage Jenkins** → **Plugins** → **Installed plugins** (or **Available plugins**) and verify:
* **Pipeline** *(Required)*: Enables Declarative `Jenkinsfile` execution.
* **Git plugin** *(Required)*: Enables `git` checkout steps.
* **SSH Build Agents plugin** *(Required for Linux VMs)*: Allows the Jenkins controller to connect to remote Linux servers over SSH.
* **Pipeline: Basic Steps** *(Bundled)*: Provides `stash`, `unstash`, `input`, and `timeout`.

### C. Global Tool Configuration (`mymaven`)
1. Go to **Manage Jenkins** → **Tools** → **Maven installations** → **Add Maven**.
2. Set **Name** to `mymaven` (exact lowercase match).
3. Check **Install automatically** (Jenkins automatically installs `mymaven` onto whichever remote agent node runs a stage).
4. Click **Save**.

### D. How to Register & Label Agent Nodes in Jenkins
For each server (`linux-node`, `sandbox-server`, `dev-server`, `stage-server`, `prod-server`):

1. Go to **Manage Jenkins** → **Nodes** → **New Node**.
2. Enter a **Node name** (e.g., `linux-worker-01`), select **Permanent Agent**, and click **Create**.
3. Configure the node fields:
   * **Remote root directory:** `/home/jenkins/agent` (dedicated local directory on that agent).
   * **Number of executors:** `2` (number of parallel jobs this node can run at once).
   * **Labels:** Enter the label(s) matched by your pipeline (e.g., `linux-node` or `dev-server`).
   * **Usage:** Select **Only build jobs with label expressions matching this node** (prevents random `agent any` jobs from accidentally running on `prod-server`).
   * **Launch method:** Select **Launch agents via SSH**, enter the agent's IP/hostname, select SSH credentials, and click **Save**.
4. Verify that the node appears **Online** under **Manage Jenkins** → **Nodes**.

---

## 3. Pipeline Examples (4 Multi-Node & Environment Topologies)

---

### Example 1: Original 2-Node Pipeline (`agent any` + `linux-node`)
**Use Case:** Builds the package on any available node (`agent any`) and runs the test suite on a dedicated Linux test machine (`linux-node`). Each node clones the repository independently.

```groovy
pipeline {
    agent none

    tools {
        maven 'mymaven'
    }

    stages {
        stage('Build on Dev Server') {
            agent any // Runs on any available node
            steps {
                git '[https://github.com/Sonal0409/DevOpsClassCodes.git](https://github.com/Sonal0409/DevOpsClassCodes.git)'
                sh 'mvn package'
            }
        }

        stage('Build on Test server') {
            agent {
                label 'linux-node' // Runs strictly on the node labeled 'linux-node'
            }
            steps {
                git '[https://github.com/Sonal0409/DevOpsClassCodes.git](https://github.com/Sonal0409/DevOpsClassCodes.git)'
                sh 'mvn test'
            }
        }
    }
}
```

---

### Example 2: 2-Server Dedicated Topology (`build-server` → `test-server` with Artifact Transfer)
**Use Case:** Uses two dedicated servers—`build-server` compiles and packages the `.jar` once, `stash`es the artifact, and transfers it to `test-server` so you test the **exact compiled binary** without rebuilding.

* **Required Node Labels:** `build-server`, `test-server`

```groovy
pipeline {
    agent none

    tools {
        maven 'mymaven'
    }

    stages {
        stage('Checkout & Package on Build Server') {
            agent {
                label 'build-server'
            }
            steps {
                git '[https://github.com/Sonal0409/DevOpsClassCodes.git](https://github.com/Sonal0409/DevOpsClassCodes.git)'
                sh 'mvn clean package -DskipTests'
                // Save the built artifact so test-server can download it
                stash name: 'compiled-app', includes: 'target/*.jar, pom.xml, src/**'
            }
        }

        stage('Verify & Test on Test Server') {
            agent {
                label 'test-server'
            }
            steps {
                // Pull the exact artifact built on build-server
                unstash 'compiled-app'
                sh 'echo "Running tests on node: ${NODE_NAME}"'
                sh 'mvn test'
            }
        }
    }
}
```

---

### Example 3: 3-Server Environment Pipeline (`dev-server` → `qa-server` → `prod-server`)
**Use Case:** Classic 3-tier server architecture where code is built on `dev-server`, integration-tested on `qa-server`, and promoted to `prod-server` after manual approval.

* **Required Node Labels:** `dev-server`, `qa-server`, `prod-server`

```groovy
pipeline {
    agent none

    tools {
        maven 'mymaven'
    }

    stages {
        stage('Dev Build') {
            agent {
                label 'dev-server'
            }
            steps {
                git '[https://github.com/Sonal0409/DevOpsClassCodes.git](https://github.com/Sonal0409/DevOpsClassCodes.git)'
                sh 'mvn clean package'
                stash name: 'release-jar', includes: 'target/*.jar'
            }
        }

        stage('QA / Integration Verification') {
            agent {
                label 'qa-server'
            }
            steps {
                unstash 'release-jar'
                sh '''
                  echo "Verifying artifact on QA node: ${NODE_NAME}"
                  ls -lh target/*.jar
                '''
            }
        }

        stage('Production Approval') {
            // Runs without locking any server executor while waiting for human approval
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input(
                        id: 'ProdDeployApproval',
                        message: 'QA passed. Approve deployment to Production Server?',
                        ok: 'Deploy to Prod'
                    )
                }
            }
        }

        stage('Deploy to Production') {
            agent {
                node {
                    label 'prod-server'
                    customWorkspace '/opt/jenkins/prod-deploy'
                }
            }
            steps {
                unstash 'release-jar'
                sh '''
                  echo "Deploying artifact on Production node: ${NODE_NAME}"
                  mkdir -p /opt/app/releases
                  cp target/*.jar /opt/app/releases/app-latest.jar
                '''
            }
        }
    }
}
```

---

### Example 4: Full 4-Environment Enterprise Pipeline (`Sandbox` → `Dev` → `Stage` → `Prod`)
**Use Case:** Complete multi-environment promotion pipeline across four isolated environments (`sandbox-node`, `dev-node`, `stage-node`, `prod-node`) with environment-specific variables, automated tests in `Dev`/`Stage`, and a release approval gate before `Prod`.

* **Required Node Labels:** `sandbox-node`, `dev-node`, `stage-node`, `prod-node`

```groovy
pipeline {
    agent none

    tools {
        maven 'mymaven'
    }

    stages {
        stage('1. Sandbox — Quick Compile & Smoke Check') {
            agent {
                label 'sandbox-node'
            }
            environment {
                APP_ENV = 'sandbox'
            }
            steps {
                git '[https://github.com/Sonal0409/DevOpsClassCodes.git](https://github.com/Sonal0409/DevOpsClassCodes.git)'
                sh '''
                  echo "[${APP_ENV}] Running compile check on ${NODE_NAME}"
                  mvn clean compile
                '''
            }
        }

        stage('2. Dev — Unit Tests & Package') {
            agent {
                label 'dev-node'
            }
            environment {
                APP_ENV = 'dev'
            }
            steps {
                git '[https://github.com/Sonal0409/DevOpsClassCodes.git](https://github.com/Sonal0409/DevOpsClassCodes.git)'
                sh '''
                  echo "[${APP_ENV}] Building and testing on ${NODE_NAME}"
                  mvn clean package
                '''
                stash name: 'env-artifact', includes: 'target/*.jar'
            }
        }

        stage('3. Stage — Pre-Production Deployment & Verification') {
            agent {
                label 'stage-node'
            }
            environment {
                APP_ENV = 'stage'
            }
            steps {
                unstash 'env-artifact'
                sh '''
                  echo "[${APP_ENV}] Deploying release candidate to Staging node: ${NODE_NAME}"
                  mkdir -p /tmp/deploy-${APP_ENV}
                  cp target/*.jar /tmp/deploy-${APP_ENV}/
                  ls -lh /tmp/deploy-${APP_ENV}/
                '''
            }
        }

        stage('4. Gate — Release Manager Sign-Off') {
            steps {
                timeout(time: 30, unit: 'MINUTES') {
                    input(
                        id: 'StageToProdGate',
                        message: 'Staging verification complete. Promote build to PROD?',
                        ok: 'Promote to Prod'
                    )
                }
            }
        }

        stage('5. Prod — Production Release') {
            agent {
                label 'prod-node'
            }
            environment {
                APP_ENV = 'prod'
            }
            steps {
                unstash 'env-artifact'
                sh '''
                  echo "[${APP_ENV}] Deploying verified build to Production node: ${NODE_NAME}"
                  mkdir -p /tmp/deploy-${APP_ENV}
                  cp target/*.jar /tmp/deploy-${APP_ENV}/
                  ls -lh /tmp/deploy-${APP_ENV}/
                '''
            }
        }
    }
}
```

---

## 4. How to Set Up & Test Locally If You Only Have 1 Machine

If you are practicing on a single Jenkins server (without 4 separate VMs), you can still run **all 4 examples** by assigning multiple labels to your single built-in node or single Linux agent:

1. Go to **Manage Jenkins** → **Nodes** → click **Built-In Node** (or your agent) → **Configure**.
2. Set **Number of executors** to `2`.
3. In the **Labels** field, add all labels separated by spaces:
   ```text
   linux-node build-server test-server dev-server qa-server prod-server sandbox-node dev-node stage-node prod-node
   ```
4. Click **Save** and run any of the 4 pipelines—Jenkins will match every stage label immediately.

---

## 5. Common Troubleshooting

* **`Still waiting to schedule task — Waiting for next available executor on ‘linux-node’` (or `prod-node`):**
  * No online node has that exact label. Check **Manage Jenkins** → **Nodes** and verify spelling and capitalization of the node's **Labels** field.
* **`ERROR: No stash found with name 'env-artifact'`:**
  * Make sure the earlier `stash` stage ran and succeeded before the `unstash` stage executes.
* **Production node running unrelated jobs:**
  * Open the `prod-node` configuration under **Manage Jenkins** → **Nodes** and set **Usage** to **Only build jobs with label expressions matching this node**.
