# Multi-Node Agent & Shared Library Maven Pipelines (`README-maven-multinode-and-sharedlib-pipelines.md`)

This guide covers **two related Jenkins Declarative Pipelines** for Java/Maven projects:
1. **Part 1 — Multi-Node / Stage-Level Agent Pipeline:** Uses `agent none` at the top level so individual stages execute on specific Jenkins nodes (e.g., running the Dev build on any available node and running tests on a dedicated `linux-node` agent).
2. **Part 2 — Jenkins Shared Library Pipeline (`@Library`):** Uses a centralized **Jenkins Shared Library** (`sharedlib@master`) to invoke reusable Groovy pipeline steps (`mybuild()`) instead of repeating build logic across every repository.

---

## 1. Prerequisites, Plugins, Tools & Settings (Required for Both Pipelines)

Before running either pipeline, ensure the following are configured on your Jenkins server.

### A. System Requirements (On Controller & Worker Nodes)
* **Java Development Kit (JDK):** JDK 11 or JDK 17 must be installed on both the Jenkins controller and any worker agent nodes (`java -version` and `javac -version` must work).
* **Git:** Must be installed on all participating nodes to clone the source repositories (`https://github.com/Sonal0409/DevOpsClassCodes.git` and `https://github.com/Sonal0409/DevOpsCodeDemo.git`).

### B. Required Jenkins Plugins
Navigate to **Manage Jenkins** → **Plugins** → **Installed plugins** (or **Available plugins**) and verify/install:
* **Pipeline** *(Required)*: Enables Declarative `Jenkinsfile` execution.
* **Pipeline: Groovy Libraries (`pipeline-groovy-lib`)** *(Required for Part 2 — Shared Library)*: Enables loading external shared libraries via `@Library(...)` and configuring **Global Trusted Pipeline Libraries** in Jenkins system settings.
* **Git plugin** *(Required)*: Enables `git` checkout steps from GitHub.
* **SSH Build Agents plugin** *(Required if connecting a Linux worker VM over SSH for Part 1)*.

### C. Global Tool Configuration (`mymaven` — CRITICAL)
Both pipelines declare `tools { maven 'mymaven' }`. The tool name in Jenkins **must match `'mymaven'` exactly** (case-sensitive):

1. Go to **Manage Jenkins** → **Tools**.
2. Scroll down to **Maven installations** and click **Add Maven**.
3. Set **Name** to:
   ```text
   mymaven
   ```
4. Check **Install automatically** (select a Maven version such as `3.9.x`), **or** uncheck it and enter your local `MAVEN_HOME` directory path.
5. Click **Save**.

---

## Part 1: Multi-Node Agent Pipeline (`agent none` & `label 'linux-node'`)

### 1. What This Pipeline Does & Why It Exists
In multi-server Jenkins architectures, you rarely run every stage on the built-in Jenkins controller node:
* Setting **`agent none`** at the top level tells Jenkins **not** to allocate a single workspace/executor for the entire pipeline.
* Instead, **each `stage` declares its own `agent`**:
  * **Stage 1 (`Build on Dev Server`):** Uses `agent any` to clone `https://github.com/Sonal0409/DevOpsClassCodes.git` and run `mvn package` on any available node.
  * **Stage 2 (`Build on Test server`):** Uses `agent { label 'linux-node' }` to target a specific Linux agent labeled `linux-node`, clone `https://github.com/Sonal0409/DevOpsClassCodes.git` into that node's workspace, and run `mvn test`.

> **Important Note on Separate Workspaces:** Because Stage 1 and Stage 2 run on different agents, they do **not** share the same filesystem directory—which is why both stages include their own `git` checkout step.

### 2. How to Configure the `linux-node` Agent in Jenkins (Required Before Running)
If no Jenkins node has the label `linux-node`, Stage 2 will stay stuck waiting (`"Waiting for next available executor on ‘linux-node’"`). To configure it:

1. Go to **Manage Jenkins** → **Nodes**.
2. Either click **New Node** (to add a remote Linux VM via SSH/Inbound agent) **or** click the **Gear icon (Configure)** next to an existing Linux agent node.
3. In the **Labels** field, enter:
   ```text
   linux-node
   ```
   *(If multiple labels exist, separate them with spaces, e.g., `linux ubuntu linux-node`.)*
4. Set **Usage** to **Use this node as much as possible** (or **Only build jobs with label expressions matching this node**).
5. Ensure the node shows **Online** (no red cross) under **Manage Jenkins** → **Nodes**.

### 3. Pipeline Code (`Jenkinsfile` — Multi-Node)

```groovy
pipeline {
    agent none // No global agent; each stage allocates its own node

    tools {
        maven 'mymaven' // Automatically provisions/uses 'mymaven' on whichever agent runs the stage
    }

    stages {
        stage('Build on Dev Server') {
            agent any // Runs on any available node (including controller if executors > 0)
            steps {
                git '[https://github.com/Sonal0409/DevOpsClassCodes.git](https://github.com/Sonal0409/DevOpsClassCodes.git)'
                sh 'mvn package'
            }
        }

        stage('Build on Test server') {
            agent {
                label 'linux-node' // Runs strictly on an online agent tagged with label 'linux-node'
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

## Part 2: Jenkins Shared Library Pipeline (`@Library('sharedlib@master')`)

### 1. What This Pipeline Does & Why It Exists
When an organization has dozens of repositories using the same Maven build steps, copying and pasting `sh 'mvn clean package'` into every `Jenkinsfile` becomes hard to maintain.

A **Jenkins Shared Library** solves this by storing reusable Groovy functions in a separate Git repository (inside a `vars/` folder):
* **`@Library('sharedlib@master') _`** loads the shared library named `sharedlib` from its `master` branch at the top of the `Jenkinsfile`. *(The trailing underscore `_` is required Groovy syntax when loading a library without importing a specific class directly beneath it.)*
* **`mybuild()`** calls the custom global step defined in `vars/mybuild.groovy` inside your shared library repository.

### 2. How to Configure the Shared Library in Jenkins (CRITICAL STEP)
Before running this pipeline, you must register `sharedlib` in Jenkins system settings:

1. Ensure you have a Shared Library Git repository structured like this:
   ```text
   your-shared-library-repo/
   └── vars/
       └── mybuild.groovy
   ```
   Example `vars/mybuild.groovy` file:
   ```groovy
   def call() {
       echo "Running standardized Maven build from Shared Library..."
       sh 'mvn clean package'
   }
   ```
2. In Jenkins, go to **Manage Jenkins** → **System** (or **Configure System**).
3. Scroll down to the **Global Trusted Pipeline Libraries** (or **Global Pipeline Libraries**) section and click **Add**.
4. Configure the fields exactly as follows:
   * **Name:** `sharedlib` *(must match `'sharedlib'` in `@Library('sharedlib@master')`)*
   * **Default version:** `master` *(or `main`, depending on your library repo's default branch)*
   * **Retrieval method:** Select **Modern SCM** → **Git**
   * **Project Repository:** Enter the Git URL of your shared library repository (and add credentials if the repo is private).
5. Click **Save**.

### 3. Pipeline Code (`Jenkinsfile` — Shared Library)

```groovy
@Library('sharedlib@master') _

pipeline {
    agent any

    tools {
        maven 'mymaven'
    }

    stages {
        stage('Checkout code') {
            steps {
                git branch: 'master', url: '[https://github.com/Sonal0409/DevOpsCodeDemo.git](https://github.com/Sonal0409/DevOpsCodeDemo.git)'
            }
        }

        stage('Build') {
            steps {
                // Calls vars/mybuild.groovy from your configured 'sharedlib' repository
                mybuild()
            }
        }
    }
}
```

> **Branch Check Tip:** Verify whether `https://github.com/Sonal0409/DevOpsCodeDemo.git` uses `master` or `main` as its default branch. If it uses `main`, update `git branch: 'main'` accordingly.

---

## 3. Step-by-Step: How to Create Jobs for These Pipelines in Jenkins

1. Open your **Jenkins Dashboard** and click **New Item**.
2. Enter a descriptive name:
   * For Part 1: `Maven-MultiNode-Pipeline`
   * For Part 2: `Maven-SharedLibrary-Pipeline`
3. Select **Pipeline** and click **OK**.
4. Scroll down to the **Pipeline** section:
   * Set **Definition** to **Pipeline script** (or **Pipeline script from SCM** if storing the `Jenkinsfile` in Git).
   * Paste the desired `Jenkinsfile` from Part 1 or Part 2 into the **Script** box.
5. Click **Save**, then click **Build Now**.

---

## 4. Common Troubleshooting

* **`Still waiting to schedule task — Waiting for next available executor on ‘linux-node’`:**
  * Go to **Manage Jenkins** → **Nodes** and confirm that at least one online node has `linux-node` listed under **Labels** and has **Number of executors** set to `1` or higher.
* **`ERROR: Could not find library sharedlib`:**
  * Go to **Manage Jenkins** → **System** → **Global Trusted Pipeline Libraries** and confirm the library **Name** is spelled `sharedlib` and the branch `master` exists in the library repository.
* **`java.lang.NoSuchMethodError: No such DSL method 'mybuild' found`:**
  * Your `sharedlib` repository is missing `vars/mybuild.groovy`, or the file does not define a `def call() { ... }` method.
* **`stderr: fatal: couldn't find remote ref master`:**
  * The target repository uses `main` instead of `master`. Change `branch: 'master'` to `branch: 'main'`.
