# Jenkins Shared Libraries for Maven Pipelines (`README-maven-shared-libraries-pipelines.md`)

This guide explains how **Jenkins Shared Libraries** work and documents **two Maven pipeline setups** that use reusable Groovy functions stored in a shared library repository:
1. **Pipeline A (`#1-Dec2026`):** Uses `@Library('sharedlib@master') _` and calls a single reusable build function `mybuild()`.
2. **Pipeline B (`shared libraries`):** Uses `@Library('sharedlib') _` and calls multiple reusable library functions—`repo(...)`, `build(...)`, and `filterlogs(...)`—to clone a repository, run Maven lifecycle phases (`Compile`, `Build`), and filter build warnings.

---

## 1. What Is a Jenkins Shared Library & Why Use It?

Without a Shared Library, if you have 10 or 50 Jenkins pipelines that all compile Java code, package JARs, or check logs, you end up copying and pasting the same shell/Groovy code into every `Jenkinsfile`. When a build standard changes, you have to edit dozens of files.

A **Jenkins Shared Library** solves this by placing reusable Groovy steps in a separate Git repository under the `vars/` directory:
* Any Groovy file inside `vars/<functionName>.groovy` with a `def call(...)` method becomes a **global step / DSL function** (`<functionName>(...)`) available to any pipeline that loads the library.
* The **`@Library(...)`** annotation at the top of a `Jenkinsfile` tells Jenkins to load that library before running the pipeline:
  * `@Library('sharedlib@master') _` loads the library named `sharedlib` specifically from its `master` branch.
  * `@Library('sharedlib') _` loads the library named `sharedlib` using its **Default version** configured in Jenkins (such as `master` or `main`).
  * The trailing underscore `_` is required Groovy syntax when annotating a `Jenkinsfile` without immediately writing an `import` statement on the next line.

---

## 2. Prerequisites, Plugins, Tools & Shared Library Setup

### A. System Requirements
* **Java Development Kit (JDK):** JDK 11 or JDK 17 installed on the Jenkins controller/agent (`java -version` must work).
* **Git:** Installed on the Jenkins controller/agent to clone the source repositories (`https://github.com/Sonal0409/DevOpsCodeDemo.git` and `https://github.com/dillibabugs/DevOpsCodeDemo-maven.git`) as well as the Shared Library Git repository.

### B. Required Jenkins Plugins
Go to **Manage Jenkins** → **Plugins** → **Installed plugins** (or **Available plugins**) and ensure:
* **Pipeline** *(Required)*: Enables Declarative `Jenkinsfile` execution.
* **Pipeline: Groovy Libraries (`pipeline-groovy-lib`)** *(Required)*: Enables `@Library(...)` loading and the **Global Trusted Pipeline Libraries** configuration UI.
* **Git plugin** *(Required)*: Enables `git` repository checkouts.

### C. Global Tool Configuration (`mymaven` — CRITICAL)
Both pipelines specify `tools { maven 'mymaven' }`. The name in Jenkins **must match `'mymaven'` exactly** (case-sensitive):

1. Go to **Manage Jenkins** → **Tools**.
2. Scroll to **Maven installations** and click **Add Maven**.
3. Set **Name** to:
   ```text
   mymaven
   ```
4. Check **Install automatically** (pick a Maven version such as `3.9.x`), **or** uncheck it and specify your `MAVEN_HOME` path.
5. Click **Save**.

### D. Registering `sharedlib` in Jenkins System Settings (CRITICAL)
Before running either pipeline, register `sharedlib` in Jenkins:

1. Go to **Manage Jenkins** → **System** (or **Configure System**).
2. Scroll down to **Global Trusted Pipeline Libraries** (or **Global Pipeline Libraries**) and click **Add**.
3. Configure the fields:
   * **Name:** `sharedlib` *(must match `'sharedlib'` in `@Library(...)`)*
   * **Default version:** `master` *(or `main`, matching your shared library repository's default branch)*
   * **Retrieval method:** Select **Modern SCM** → **Git**
   * **Project Repository:** Enter the Git URL of your Shared Library repository (and select credentials if private).
   * *(Optional)* Check **Load implicitly** if you want libraries loaded automatically without `@Library`, though keeping explicit `@Library('sharedlib...') _` in the `Jenkinsfile` is clearer and self-documenting.
4. Click **Save**.

---

## 3. Shared Library Repository Structure (`vars/*.groovy`)

Your Shared Library Git repository should have a `vars/` folder containing one `.groovy` file per reusable function:

```text
jenkins-shared-library-repo/
└── vars/
    ├── mybuild.groovy      # Used in Pipeline A: mybuild()
    ├── repo.groovy         # Used in Pipeline B: repo(url)
    ├── build.groovy        # Used in Pipeline B: build(action)
    └── filterlogs.groovy   # Used in Pipeline B: filterlogs(level, maxLines)
```

### Example Implementations for `vars/*.groovy`

#### 1. `vars/mybuild.groovy` (for Pipeline A)
```groovy
def call() {
    echo "=== Executing standard Maven build via sharedlib (mybuild) ==="
    sh 'mvn clean package'
}
```

#### 2. `vars/repo.groovy` (for Pipeline B)
```groovy
def call(String repoUrl, String branch = 'master') {
    echo "=== Cloning repository: ${repoUrl} (branch: ${branch}) ==="
    git branch: branch, url: repoUrl
}
```

#### 3. `vars/build.groovy` (for Pipeline B)
```groovy
def call(String phase) {
    echo "=== Running build phase: ${phase} ==="
    switch(phase) {
        case 'Compile':
            sh 'mvn compile'
            break
        case 'Build':
            sh 'mvn package'
            break
        default:
            error "Unsupported build phase '${phase}'. Expected 'Compile' or 'Build'."
    }
}
```

#### 4. `vars/filterlogs.groovy` (for Pipeline B)
```groovy
def call(String level = 'WARNING', int maxLines = 5) {
    echo "=== Filtering build logs for '${level}' (up to ${maxLines} lines) ==="
    sh """
      mvn -q clean compile | grep -i "${level}" | head -n ${maxLines} || true
    """
}
```

---

## 4. Pipeline Code Examples

### Pipeline A: Single Shared Library Build Step (`@Library('sharedlib@master')`)
**What it does:** Explicitly loads `sharedlib` from the `master` branch, checks out `https://github.com/Sonal0409/DevOpsCodeDemo.git`, and calls `mybuild()` from `vars/mybuild.groovy`.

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
                // Calls vars/mybuild.groovy from your shared library
                mybuild()
            }
        }
    }
}
```

---

### Pipeline B: Multi-Function Shared Library (`repo()`, `build()`, and `filterlogs()`)
**What it does:** Loads `sharedlib` using its configured default branch, uses `repo(...)` to check out `https://github.com/dillibabugs/DevOpsCodeDemo-maven.git`, and runs `build('Compile')`, `build('Build')`, and `filterlogs('WARNING', 5)` inside `Build and compile code`.

```groovy
@Library('sharedlib') _

pipeline {
    agent any

    tools {
        maven 'mymaven'
    }

    stages {
        stage('Checkout code') {
            steps {
                // Calls vars/repo.groovy to clone the target Maven repository
                repo('[https://github.com/dillibabugs/DevOpsCodeDemo-maven.git](https://github.com/dillibabugs/DevOpsCodeDemo-maven.git)')
            }
        }

        stage('Build and compile code') {
            steps {
                // Calls vars/build.groovy and vars/filterlogs.groovy from your shared library
                build('Compile')
                build('Build')
                filterlogs('WARNING', 5)
            }
        }
    }
}
```

---

## 5. Step-by-Step: How to Create & Run These Jobs in Jenkins

1. Open **Jenkins Dashboard** and click **New Item**.
2. Enter a job name (e.g., `SharedLib-MyBuild-Pipeline` or `SharedLib-Repo-Build-FilterLogs`).
3. Select **Pipeline** and click **OK**.
4. Scroll to the **Pipeline** section:
   * Choose **Pipeline script** and paste either Pipeline A or Pipeline B into the **Script** editor (or choose **Pipeline script from SCM** if storing the `Jenkinsfile` in Git).
5. Click **Save**, then click **Build Now**.
6. Open the build's **Console Output** to see Jenkins fetch `sharedlib` and execute each `vars/*.groovy` step.

---

## 6. Common Troubleshooting

* **`ERROR: Could not find library sharedlib`:**
  * Check **Manage Jenkins** → **System** → **Global Trusted Pipeline Libraries** and confirm the library is named `sharedlib` and the branch (`master` or default) exists in the library Git repo.
* **`groovy.lang.MissingMethodException: No signature of method: ...repo() is applicable for argument types: (String)`:**
  * Confirm `vars/repo.groovy` exists in the `vars/` directory of your `sharedlib` repository and defines `def call(String repoUrl, ...)`.
* **`ERROR: No tool named mymaven found`:**
  * Add a Maven installation named `mymaven` under **Manage Jenkins** → **Tools** → **Maven installations**.
