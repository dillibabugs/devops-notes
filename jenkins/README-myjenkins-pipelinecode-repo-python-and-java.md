# Repository Pipeline Bundle: Python CI & Java Maven CI with PMD & JUnit (`README-myjenkins-pipelinecode-repo-python-and-java.md`)

This guide documents **two complete Jenkins Declarative Pipelines** (`Jenkinsfile` for Python and `Jenkinsfile-java` for Java/Maven) stored in `myjenkins-pipelinecode-repo`:
1. **Part 1 — Python CI Pipeline (`Jenkinsfile`):** Checks out the Python sample repository, verifies `python3`, creates a `.venv` virtual environment, installs dependencies from `requirements.txt`, lints code with `flake8`, and runs `pytest` with JUnit XML and coverage XML output.
2. **Part 2 — Java Maven CI Pipeline (`Jenkinsfile-java`):** Uses the `mymaven` tool to check out `https://github.com/Sonal0409/DevOpsCodeDemo.git`, compile (`mvn compile`), run PMD static analysis (`mvn pmd:pmd`) with `recordIssues` / `pmdParser`, run unit tests (`mvn test`) with `junit` Surefire report publishing, and package the build (`mvn package`).

---

## 1. Overview: What Each Pipeline Does & How They Differ

Both pipelines automate Continuous Integration (CI), but for two different language stacks and reporting setups:

| Aspect | Part 1: Python (`Jenkinsfile`) | Part 2: Java / Maven (`Jenkinsfile-java`) |
| :--- | :--- | :--- |
| **Target Stack** | Python 3, `.venv`, `flake8`, `pytest` | Java / Maven (`mymaven`), PMD, Surefire |
| **Source Repo** | `https://github.com/MyORG-04May-DevOps/Jenkins-Python-Pipeline-demo.git` | `https://github.com/Sonal0409/DevOpsCodeDemo.git` |
| **Static Analysis** | `flake8 app.py tests/` (PEP 8 / lint checks) | `mvn pmd:pmd` + `recordIssues(... pmdParser(pattern: '**/pmd.xml'))` |
| **Test Execution & Reports** | `pytest tests --junitxml=reports/test-results.xml --cov=app --cov-report=xml` | `mvn test` + `junit '**/target/surefire-reports/*.xml'` |
| **Build / Packaging Step** | Generates test & coverage reports (no JAR/wheel packaging stage in this script) | `mvn package` |

---

## 2. Prerequisites, Plugins, Tools & Settings

Configure these requirements before running either pipeline in Jenkins.

### A. System Requirements (On the Jenkins Server / Agent)
* **For Part 1 (Python — Linux/macOS agent):**
  * **Git** installed and in `PATH`.
  * **Python 3** (`python3 --version` works) plus virtual environment support (`python3 -m venv` and `pip`). On Debian/Ubuntu:
    ```bash
    sudo apt update && sudo apt install -y python3-venv python3-pip git
    ```
* **For Part 2 (Java / Maven — Linux/macOS agent):**
  * **JDK (Java 11 or Java 17)** installed (`java -version` and `javac -version` work) so Maven can compile Java code.
  * **Git** installed and in `PATH`.

### B. Required & Optional Jenkins Plugins
Go to **Manage Jenkins** → **Plugins** → **Installed plugins** (or **Available plugins**) and verify:
* **Pipeline** *(Required for both)*: Enables Declarative `Jenkinsfile` execution.
* **Git plugin** *(Required for both)*: Enables `git` checkout steps.
* **Warnings Next Generation Plugin (`warnings-ng`)** *(Required for Part 2 `Jenkinsfile-java`)*: Provides the `recordIssues` step and `pmdParser` to parse `**/pmd.xml` and display static analysis issues in Jenkins.
* **JUnit Plugin (`junit`)** *(Required for Part 2 `Jenkinsfile-java`)*: Provides the `junit` step to parse `**/target/surefire-reports/*.xml` and show test trends.
* **Workspace Cleanup Plugin** *(Optional)*: Useful if you want to clean workspaces (`cleanWs()`) between builds.

### C. Global Tool Configuration (`mymaven` — Required for Part 2)
`Jenkinsfile-java` declares `tools { maven 'mymaven' }`. The tool name **must match `'mymaven'` exactly** (case-sensitive):

1. Go to **Manage Jenkins** → **Tools**.
2. Scroll to **Maven installations** and click **Add Maven**.
3. Set **Name** to:
   ```text
   mymaven
   ```
4. Check **Install automatically** (select a Maven version such as `3.9.x`), **or** uncheck it and specify your `MAVEN_HOME` path.
5. Click **Save**.

*(Part 1 does not need a Maven tool entry; it uses the system `python3` binary directly.)*

---

## 3. Part 1: Python Pipeline Code (`Jenkinsfile`)

### Stage-by-Stage Flow
1. **Clone the code:** Clones `https://github.com/MyORG-04May-DevOps/Jenkins-Python-Pipeline-demo.git`.
2. **Check Python:** Prints `python3 --version` and `which python3`.
3. **Setup Virtual Environment:** Creates `.venv`, upgrades `pip`, and installs `requirements.txt`.
4. **Review code:** Runs `flake8 app.py tests/` inside `.venv`.
5. **Test the code:** Runs `pytest` with `--junitxml=reports/test-results.xml` and `--cov=app --cov-report=xml`.

```groovy
pipeline {
    agent any

    environment {
        VENV_PATH = ".venv"
        PYTHONPATH = '.'
    }

    stages {
        stage('Clone the code') {
            steps {
                git '[https://github.com/MyORG-04May-DevOps/Jenkins-Python-Pipeline-demo.git](https://github.com/MyORG-04May-DevOps/Jenkins-Python-Pipeline-demo.git)'
            }
        }

        stage('Check Python') {
            steps {
                sh '''
                  python3 --version
                  which python3
                '''
            }
        }

        stage('Setup Virtual Environment') {
            steps {
                sh '''
                  python3 -m venv ${VENV_PATH}
                  . ${VENV_PATH}/bin/activate
                  pip install --upgrade pip
                  pip install -r requirements.txt
                '''
            }
        }

        stage('Review code') {
            steps {
                sh '''
                  . ${VENV_PATH}/bin/activate
                  flake8 app.py tests/
                '''
            }
        }

        stage('Test the code') {
            steps {
                sh '''
                  . ${VENV_PATH}/bin/activate
                  pytest tests --junitxml=reports/test-results.xml --cov=app --cov-report=xml
                '''
            }
        }
    }
}
```

---

## 4. Part 2: Java Maven Pipeline Code (`Jenkinsfile-java`)

### Stage-by-Stage Flow
1. **Checkout the code:** Clones `https://github.com/Sonal0409/DevOpsCodeDemo.git`.
2. **Compile Code:** Runs `mvn compile`.
3. **Review the Code:** Runs `mvn pmd:pmd`, and on `post { success { ... } }` calls `recordIssues sourceCodeRetention: 'LAST_BUILD', tools: [pmdParser(pattern: '**/pmd.xml')]`.
4. **Run Unit Tests:** Runs `mvn test`, and in `post { always { ... } }` publishes JUnit reports via `junit '**/target/surefire-reports/*.xml'`.
5. **Build the code:** Runs `mvn package`.

```groovy
pipeline {
    agent any // Any == Current Jenkins Server / available agent

    tools {
        maven 'mymaven' // Must match the exact Maven tool name configured in Manage Jenkins -> Tools
    }

    stages {
        stage('Checkout the code') {
            steps {
                git '[https://github.com/Sonal0409/DevOpsCodeDemo.git](https://github.com/Sonal0409/DevOpsCodeDemo.git)'
                // Optional branch example: git branch: 'dev', url: '[https://github.com/Sonal0409/DevOpsCodeDemo.git](https://github.com/Sonal0409/DevOpsCodeDemo.git)'
            }
        }

        stage('Compile Code') {
            steps {
                sh 'mvn compile'
            }
        }

        stage('Review the Code') {
            steps {
                sh 'mvn pmd:pmd'
            }
            post {
                success {
                    recordIssues sourceCodeRetention: 'LAST_BUILD', tools: [pmdParser(pattern: '**/pmd.xml')]
                }
            }
        }

        stage('Run Unit Tests') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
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

---

## 5. Step-by-Step: How to Set Up Both Jobs in Jenkins

### Setting Up the Python Job (`Jenkinsfile`)
1. On the **Jenkins Dashboard**, click **New Item**.
2. Name it (e.g., `Repo-Python-CI-Pipeline`), choose **Pipeline**, and click **OK**.
3. Under **Pipeline**, choose **Pipeline script** and paste the `Jenkinsfile` code from **Section 3** (or select **Pipeline script from SCM** and set **Script Path** to `Jenkinsfile` if loading from your repo).
4. Click **Save** and click **Build Now**.

### Setting Up the Java Maven Job (`Jenkinsfile-java`)
1. On the **Jenkins Dashboard**, click **New Item**.
2. Name it (e.g., `Repo-Java-Maven-CI-Pipeline`), choose **Pipeline**, and click **OK**.
3. Under **Pipeline**, choose **Pipeline script** and paste the `Jenkinsfile-java` code from **Section 4** (or select **Pipeline script from SCM** and set **Script Path** to `Jenkinsfile-java` if loading from your repo).
4. Click **Save** and click **Build Now**.

---

## 6. Common Troubleshooting

* **`No such DSL method 'recordIssues'` or `'pmdParser'`:**
  * Install the **Warnings Next Generation (`warnings-ng`)** plugin under **Manage Jenkins** → **Plugins** and restart/reload Jenkins if prompted.
* **`No such DSL method 'junit'`:**
  * Install the **JUnit** plugin under **Manage Jenkins** → **Plugins**.
* **`ERROR: No tool named mymaven found`:**
  * Add a Maven installation named `mymaven` under **Manage Jenkins** → **Tools** → **Maven installations**.
* **`python3: Error while finding module specification for 'venv'`:**
  * Install `python3-venv` on the agent (`sudo apt install -y python3-venv`).
