# Maven CI Pipeline with Stage-Level Error Handling (`README-maven-error-handling-pipeline.md`)

This guide explains how to set up, configure, and run a Jenkins Declarative Pipeline for a Java/Maven project that uses **`catchError`** to handle stage failures gracefully without stopping subsequent stages from executing.

---

## 1. Overview: What This Pipeline Does & Why It Exists

Normally in Jenkins, if a single stage fails (for example, a code-style check or a unit test fails), the entire pipeline aborts immediately and skips all remaining stages.

This pipeline solves that problem by wrapping the **Review**, **Test**, and **Build** stages inside Jenkins' built-in `catchError` block:
* If a stage fails, Jenkins marks **that specific stage as `FAILURE`** (shown in red in Stage View) so you immediately see what broke.
* However, it sets the overall `buildResult` to `SUCCESS` (or allows execution to continue) so **all remaining stages still run** in a single pipeline execution.

### Pipeline Stages Breakdown
1. **Clone the repo:** Downloads the Java/Maven source code from GitHub (`https://github.com/Sonal0409/DevOpsCodeDemo.git`).
2. **Review the code:** Runs Maven PMD static code analysis to check for bad coding practices, unused variables, or potential bugs. Wrapped in `catchError` so review warnings/errors do not block testing or packaging.
3. **test the code:** Runs unit tests via Maven (`mvn test`). Wrapped in `catchError` so test failures are recorded without blocking the build stage.
4. **Build the code:** Compiles and packages the application into a `.jar`/`.war` artifact using `mvn package`. Wrapped in `catchError`.

---

## 2. Prerequisites, Plugins, Tools & Settings

Before creating the job, make sure your Jenkins server has the following tools, plugins, and configurations set up.

### A. System Requirements (On the Jenkins Server / Agent)
* **Java Development Kit (JDK):** JDK 11 or JDK 17 must be installed on the Jenkins machine/agent (`java -version` and `javac -version` must work), because Maven requires Java to compile code.
* **Git:** Must be installed on the Jenkins agent to clone the repository.

### B. Required & Optional Jenkins Plugins
Go to **Manage Jenkins** → **Plugins** → **Installed plugins** (or **Available plugins**) and verify/install:
* **Pipeline** *(Required)*: Enables Declarative `Jenkinsfile` execution and `catchError` step support (part of `workflow-basic-steps`).
* **Git plugin** *(Required)*: Enables `git` checkout steps from GitHub.
* **Maven Integration / Pipeline Maven Integration** *(Recommended)*: Helps Jenkins manage Maven installations and parse Maven build logs cleanly.
* **Warnings Next Generation Plugin** *(Optional)*: If you later want Jenkins to parse and graph PMD XML reports visually in the UI.

### C. Global Tool Configuration (CRITICAL STEP)
This pipeline specifically calls `tools { maven 'mymaven' }`. **The name in Jenkins Global Tools MUST match `'mymaven'` character-for-character** (case-sensitive), or the build will fail immediately with `ERROR: No tool named mymaven found`.

1. Go to **Manage Jenkins** → **Tools**.
2. Scroll down to the **Maven installations** section and click **Add Maven**.
3. Set **Name** to:
   ```text
   mymaven
   ```
4. Choose **either**:
   * **Install automatically** *(Recommended for easy setup)*: Check **Install automatically**, select a Maven version (e.g., `3.9.x`) from Apache, and Jenkins will download and configure it automatically on the first run.
   * **Use pre-installed Maven**: Uncheck **Install automatically** and enter the `MAVEN_HOME` path on your server (e.g., `/opt/maven` or `/usr/share/maven`).
5. *(Optional)* Under **JDK installations** on the same page, ensure Java is either in the system `PATH` or configured as a JDK tool.
6. Click **Save**.

### D. Recommended Job Settings
* **Linux/macOS vs. Windows Agents:** This pipeline uses `sh` (shell) steps, which run on **Linux** and **macOS** agents. If running on a **Windows** agent, change `sh` to `bat`.
* **Workspace Cleanup (Optional):** Under **Build Environment**, enable **Delete workspace before build starts** if you want a completely fresh `target/` folder on every build.

---

## 3. Important Note on Intentional vs. Accidental Typos in the Original Script

In the original learning script, two Maven commands had incomplete/misspelled goals to demonstrate how `catchError` behaves when a stage fails:
* `mvn pmd:` → Incomplete goal (causes stage to fail intentionally to test `catchError`). The valid Maven PMD command is **`mvn pmd:pmd`**.
* `mvn tes` → Typo for **`mvn test`** (causes stage to fail intentionally to test `catchError`).

Below are **both versions**:
1. **Original Demo Script** (triggers stage failures to demonstrate `catchError` in action).
2. **Production / Working Script** (uses valid `mvn pmd:pmd` and `mvn test` commands while keeping `catchError` protection).

---

## 4. Pipeline Code (`Jenkinsfile`)

### Option A: Original Demo Script (Demonstrates `catchError` on Failing Commands)

```groovy
pipeline {
    agent any // Runs on any available Jenkins agent (including the built-in controller node)

    tools {
        maven 'mymaven' // Must match the exact Maven tool name configured in Manage Jenkins -> Tools
    }

    stages {
        stage('Clone the repo') {
            steps {
                git '[https://github.com/Sonal0409/DevOpsCodeDemo.git](https://github.com/Sonal0409/DevOpsCodeDemo.git)'
            }
        }

        stage('Review the code') {
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                    sh 'mvn pmd:' // Incomplete goal: fails this stage, marks it red, and continues
                }
            }
        }

        stage('test the code') {
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                    sh 'mvn tes' // Misspelled goal: fails this stage, marks it red, and continues
                }
            }
        }

        stage('Build the code') {
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                    sh 'mvn package' // Runs even though previous stages failed
                }
            }
        }
    }
}
```

### Option B: Corrected Working Script (Valid Maven Goals + `catchError`)

```groovy
pipeline {
    agent any

    tools {
        maven 'mymaven'
    }

    stages {
        stage('Clone the repo') {
            steps {
                git '[https://github.com/Sonal0409/DevOpsCodeDemo.git](https://github.com/Sonal0409/DevOpsCodeDemo.git)'
            }
        }

        stage('Review the code') {
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                    sh 'mvn pmd:pmd'
                }
            }
        }

        stage('test the code') {
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                    sh 'mvn test'
                }
            }
        }

        stage('Build the code') {
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                    sh 'mvn package'
                }
            }
        }
    }
}
```

---

## 5. Step-by-Step: How to Set Up This Job in Jenkins

1. Log in to your **Jenkins Dashboard** and click **New Item** in the top-left menu.
2. Enter a job name (e.g., `Maven-ErrorHandling-Pipeline`).
3. Select **Pipeline** and click **OK**.
4. *(Optional)* In the **General** section, add a clear description:
   > *"Java Maven CI pipeline demonstrating stage-level catchError handling for PMD review, unit tests, and packaging."*
5. Scroll down to the **Pipeline** section:
   * **To paste directly:** Set **Definition** to **Pipeline script**, paste the code into the **Script** box, and click **Save**.
   * **To load from GitHub:** Set **Definition** to **Pipeline script from SCM**, select **Git**, enter `https://github.com/Sonal0409/DevOpsCodeDemo.git`, set the branch (e.g., `*/main` or `*/master`), set **Script Path** to `Jenkinsfile`, and click **Save**.
6. Click **Build Now** on the left sidebar to trigger the pipeline.

---

## 6. How to Read the Results & Troubleshoot

### What You Will See in Stage View
* With **Option A (Demo Script)**:
  * **Clone the repo:** Green (`SUCCESS`)
  * **Review the code:** Red (`FAILURE`) — caught by `catchError`
  * **test the code:** Red (`FAILURE`) — caught by `catchError`
  * **Build the code:** Green (`SUCCESS`) — still executed!
  * **Overall Build Icon:** Blue/Green (`SUCCESS`), because `buildResult: 'SUCCESS'` was specified inside `catchError`. *(Tip: If you want the overall build marked yellow/unstable instead of green when a stage fails, change `buildResult: 'SUCCESS'` to `buildResult: 'UNSTABLE'`.)*

### Common Troubleshooting
* **`ERROR: No tool named mymaven found`:** Go to **Manage Jenkins** → **Tools** → **Maven installations** and verify the name is spelled `mymaven` in lowercase.
* **`mvn: command not found` or `JAVA_HOME is not defined`:** Ensure JDK is installed on the Jenkins agent and either added to the system `PATH` or configured under **Manage Jenkins** → **Tools** → **JDK installations**.
