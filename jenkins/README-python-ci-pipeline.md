# Python CI/CD Pipeline: Linting, Pytest & Coverage Reporting (`README-python-ci-pipeline.md`)

This guide explains how to set up and run a declarative Jenkins pipeline for a Python application, covering code checkout, virtual environment setup, PEP 8 linting (`flake8`), unit testing with coverage (`pytest`), and publishing JUnit & coverage reports.

---

## Overview: What This Pipeline Does

This pipeline automates the continuous integration workflow for a Python project across **6 stages**:

1. **Clone the code:** Pulls the source code from the GitHub repository (`Jenkins-Python-Pipeline-demo.git`).
2. **Check Python:** Verifies that Python 3 is installed on the Jenkins agent and prints its version and executable path.
3. **Setup Virtual Environment:** Creates an isolated Python virtual environment (`.venv`), upgrades `pip`, and installs dependencies listed in `requirements.txt`.
4. **Review code:** Runs `flake8` against `app.py` and the `tests/` directory to enforce PEP 8 style and catch syntax/linting issues.
5. **Test the code:** Executes unit tests using `pytest`, generating a JUnit XML report (`reports/test-results.xml`) and an XML code coverage report (`coverage.xml`).
6. **Archive Reports:** Publishes the JUnit test results in the Jenkins UI and archives `coverage.xml` as a build artifact.

---

## Prerequisites, Plugins, Tools & Settings

Before creating the Jenkins job, configure the following on your Jenkins server/agent:

### 1. System Tools (Installed on Jenkins Agent/Machine)
* **Git:** Required to clone the GitHub repository.
* **Python 3 & `venv` module:** Python 3 must be installed and available in the system `PATH` (`python3 --version` should work).
  * On Ubuntu/Debian agents, install `python3-venv` and `pip`:
    ```bash
    sudo apt update && sudo apt install -y python3-venv python3-pip
    ```

### 2. Required & Optional Jenkins Plugins
Navigate to **Manage Jenkins** → **Plugins** → **Installed plugins** (or **Available plugins**) and install:
* **Pipeline** *(Required)*: Enables declarative `Jenkinsfile` execution.
* **Git plugin** *(Required)*: Enables `git` step checkouts from GitHub.
* **JUnit Plugin** *(Required)*: Powers the `junit 'reports/test-results.xml'` step to display test trends and pass/fail summaries.
* **Workspace Cleanup Plugin** *(Optional)*: Allows wiping the workspace (including stale `.venv` folders) before a build starts.
* **Coverage Plugin** *(Optional)*: Renders visual line and branch coverage charts directly in the Jenkins UI from `coverage.xml` (in addition to archiving the raw XML file).

### 3. Global Tool Configuration
Navigate to **Manage Jenkins** → **Tools**:
* **Git installations:** Ensure default `git` is configured (leave path as `git` if it is in the system `PATH`).
* **Python:** No special Jenkins Global Tool entry is required because this pipeline invokes the system `python3` binary directly inside shell (`sh`) steps.

### 4. Recommended Job Settings
When configuring the pipeline job:
* **Workspace Cleanup (Recommended):** Under **Build Environment** (or via a `cleanWs()` step), enable **Delete workspace before build starts** if `requirements.txt` changes frequently so `.venv` is rebuilt cleanly.
* **Linux/macOS Agent Requirement:** Because this pipeline uses `sh` steps and `. ${VENV_PATH}/bin/activate`, ensure the job runs on a **Linux or macOS** Jenkins node (for Windows agents, replace `sh` with `bat` and use `${VENV_PATH}\Scripts\activate`).

---

## Pipeline Code (`Jenkinsfile`)

```groovy
pipeline {
    agent any

    environment {
        VENV_PATH = '.venv'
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

        stage('Archive Reports') {
            steps {
                junit 'reports/test-results.xml'
                archiveArtifacts artifacts: '**/coverage.xml', allowEmptyArchive: true
            }
        }
    }
}
```

---

## How to Set Up the Job in Jenkins

1. Open your **Jenkins Dashboard** and click **New Item** in the left sidebar.
2. Enter an item name (e.g., `Python-CI-Pipeline`).
3. Select **Pipeline** and click **OK**.
4. *(Optional)* Under the **General** tab, add a description such as *"CI pipeline for Python linting, pytest execution, and report archiving"*.
5. *(Optional)* Under **Build Environment**, check **Delete workspace before build starts** for clean virtual environment builds.
6. Scroll down to the **Pipeline** section:
   * **Option A (Direct Script):** Set **Definition** to **Pipeline script**, paste the `Jenkinsfile` code above into the **Script** box, and click **Save**.
   * **Option B (From SCM):** Set **Definition** to **Pipeline script from SCM**, choose **Git**, enter the Repository URL (`https://github.com/MyORG-04May-DevOps/Jenkins-Python-Pipeline-demo.git`), specify the branch (e.g., `*/main` or `*/master`), set **Script Path** to `Jenkinsfile`, and click **Save**.
7. Click **Build Now** from the left menu to run the pipeline.

---

## Expected Output After Build

Once the build completes:
* **Stage View:** All 6 stages will display green status boxes.
* **Test Result:** A **Test Result** link will appear on the build summary page showing passed and failed `pytest` test cases.
* **Build Artifacts:** `coverage.xml` will be available for download under **Build Artifacts**.
