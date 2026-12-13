# Maven CI/CD Pipeline with Manual Approval Gate & Timeout (`README-maven-manual-approval-pipeline.md`)

This guide explains how to set up, configure, and run a Jenkins Declarative Pipeline for a Java/Maven project that pauses execution after unit testing to wait for **manual human approval** (with a 10-minute timeout) before building the final package.

---

## 1. Overview: What This Pipeline Does & Why It Exists

In real-world CI/CD workflows, you often want automated tests to run first, followed by a **human verification gate** (such as a QA engineer, tech lead, or admin review) before producing a release artifact or deploying to an environment.

This pipeline implements that pattern using Jenkins' `input` and `timeout` steps:
* After running `mvn test`, the pipeline **pauses** and displays an interactive approval dialog in the Jenkins UI (`"Do you want to proceed to build?"`).
* A `timeout(time: 10, unit: 'MINUTES')` block ensures the pipeline does **not hang forever** holding up Jenkins resources if nobody responds—if 10 minutes pass without approval, the build automatically aborts.
* Only after someone clicks **"Yes, Proceed"** does the pipeline advance to the `Build the code` (`mvn package`) stage.

### Pipeline Stages Breakdown
1. **Clone the repo:** Downloads the Java/Maven source code from GitHub (`https://github.com/Sonal0409/DevOpsCodeDemo.git`).
2. **Test the code:**
   * Runs unit tests using `mvn test`.
   * If tests pass, enters a `script` block with a **10-minute timeout** and pauses at the `input` prompt (`id: 'BuildApproval'`), waiting for an authorized user to click **Yes, Proceed** or **Abort**.
3. **Build the code:** Executes `mvn package` to compile and bundle the Java application into a `.jar`/`.war` artifact—**only executed if approval was granted**.

---

## 2. Prerequisites, Plugins, Tools & Settings

Before creating the Jenkins job, make sure the following tools, plugins, and configurations are ready.

### A. System Requirements (On the Jenkins Server / Agent)
* **Java Development Kit (JDK):** JDK 11 or JDK 17 installed on the Jenkins agent (`java -version` and `javac -version` must work).
* **Git:** Installed on the Jenkins agent to clone the GitHub repository.

### B. Required & Optional Jenkins Plugins
Navigate to **Manage Jenkins** → **Plugins** → **Installed plugins** (or **Available plugins**) and ensure these are installed:
* **Pipeline** *(Required)*: Enables Declarative `Jenkinsfile` execution.
* **Pipeline: Input Step (`pipeline-input-step`)** *(Required — bundled with standard Pipeline)*: Provides the `input(...)` step for interactive human approval prompts.
* **Pipeline: Basic Steps (`workflow-basic-steps`)** *(Required — bundled with standard Pipeline)*: Provides the `timeout(...)` step.
* **Git plugin** *(Required)*: Enables `git` checkout steps from GitHub.
* **Role-Based Authorization Strategy** *(Optional — for production security)*: If you want only specific users (e.g., `admin` or `release-managers`) to be able to click **Yes, Proceed**, install this plugin or pass `submitter: 'admin'` inside the `input` step.

### C. Global Tool Configuration (CRITICAL STEP)
This pipeline calls `tools { maven 'mymaven' }`. The name in Jenkins Global Tools **must match `'mymaven'` exactly** (case-sensitive):

1. Go to **Manage Jenkins** → **Tools**.
2. Scroll down to **Maven installations** and click **Add Maven**.
3. Set **Name** to:
   ```text
   mymaven
   ```
4. Check **Install automatically** (and select a Maven version such as `3.9.x`), **or** uncheck it and specify your local `MAVEN_HOME` directory path.
5. *(Optional)* Verify **JDK installations** if Java is not already in the system `PATH`.
6. Click **Save**.

### D. Important Pipeline Design Note (Executor Locking)
* Because `agent any` is declared at the top level of the `pipeline` block, **the Jenkins executor slot remains occupied while waiting for approval**.
* For a 10-minute timeout in learning/dev setups, keeping `agent any` at the top level is completely fine. In large production teams with long approval windows (hours/days), teams typically set `agent none` at the top level and run `input` outside an agent block so build executors stay free.

---

## 3. Pipeline Code (`Jenkinsfile`)

```groovy
pipeline {
    agent any

    tools {
        maven 'mymaven' // Must match the exact Maven tool name in Manage Jenkins -> Tools
    }

    stages {
        stage('Clone the repo') {
            steps {
                git '[https://github.com/Sonal0409/DevOpsCodeDemo.git](https://github.com/Sonal0409/DevOpsCodeDemo.git)'
            }
        }

        stage('Test the code') {
            steps {
                sh 'mvn test'

                // Wait for approval from the admin; only then execute the next stage
                script {
                    timeout(time: 10, unit: 'MINUTES') {
                        input(
                            id: 'BuildApproval',
                            message: 'Do you want to proceed to build?',
                            ok: 'Yes, Proceed'
                        )
                    }
                }
            }
        }

        stage('Build the code') {
            steps {
                sh 'mvn package'
            }
        }
    }
}
```

> **Optional Security Tip (Restricting Approval to Specific Users):**  
> If you want **only** the `admin` user to be allowed to approve the build, add the `submitter` parameter to the `input` block:
> ```groovy
> input(
>     id: 'BuildApproval',
>     message: 'Do you want to proceed to build?',
>     ok: 'Yes, Proceed',
>     submitter: 'admin'
> )
> ```

---

## 4. Step-by-Step: How to Set Up This Job in Jenkins

1. Open your **Jenkins Dashboard** and click **New Item** in the left sidebar.
2. Enter an item name (e.g., `Maven-Manual-Approval-Pipeline`).
3. Select **Pipeline** and click **OK**.
4. *(Optional)* Under **General**, add a description:
   > *"Maven CI pipeline with unit testing followed by a 10-minute manual approval gate before packaging."*
5. Scroll down to the **Pipeline** section:
   * **Option A (Direct Script):** Set **Definition** to **Pipeline script**, paste the `Jenkinsfile` code above into the **Script** box, and click **Save**.
   * **Option B (From SCM):** Set **Definition** to **Pipeline script from SCM**, select **Git**, enter `https://github.com/Sonal0409/DevOpsCodeDemo.git`, set the branch (e.g., `*/main` or `*/master`), set **Script Path** to `Jenkinsfile`, and click **Save**.
6. Click **Build Now** to start the pipeline.

---

## 5. How to Approve (or Reject) a Running Build

Once `Clone the repo` and `mvn test` finish, the build will pause in **Stage View**:

1. **Method 1 — From Stage View (Fastest):**
   * Hover your mouse cursor over the paused **`Test the code`** stage box in the **Stage View** dashboard.
   * A pop-up modal will appear displaying: **`Do you want to proceed to build?`**
   * Click **`Yes, Proceed`** to continue to `Build the code`, or click **`Abort`** to cancel the pipeline.
2. **Method 2 — From the Build Sidebar / Console Output:**
   * Click on the running build number (e.g., `#1`) in **Build History**.
   * Click **Paused for Input** in the left menu (or scroll to the bottom of **Console Output**), and click **`Yes, Proceed`**.

---

## 6. Expected Results & Troubleshooting

* **If Approved within 10 minutes:** The `Build the code` stage runs `mvn package` and the build finishes **Green (`SUCCESS`)**.
* **If Rejected (`Abort` clicked):** The build stops immediately and is marked **Grey (`ABORTED`)**; `Build the code` does not run.
* **If Timed Out (No response after 10 minutes):** Jenkins logs `Cancelling nested steps due to timeout` and marks the build **Grey (`ABORTED`)**.
* **Common Error — `ERROR: No tool named mymaven found`:** Verify under **Manage Jenkins** → **Tools** → **Maven installations** that a Maven installation named `mymaven` exists.
