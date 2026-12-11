# Jenkins Maven Integration & Code Review Pipeline

## Project Overview

This project sets up Jenkins Freestyle jobs using the Maven repository `https://github.com/dillibabugs/DevOpsCodeDemo-maven.git` (`master` branch) to:
1. Build and package the Maven project.
2. Run PMD static code analysis and record report findings using the Warnings plugin.
3. Run PMD analysis and trigger a downstream job when the build is stable.
4. Run a 5-job sequential downstream flow (`clean` -> `compile` -> `pmd:pmd` -> `test` -> `package`) where each job triggers the next only if the build is stable.

## Maven Lifecycle, `package`, and `pmd:pmd`

### Default Lifecycle Phases
In Maven's **`default` lifecycle**, calling a phase automatically runs all preceding phases in that lifecycle in order up to that phase:

```text
validate -> compile -> test -> package -> verify -> install -> deploy
```

### What `package` Covers
When you run `mvn package`, Maven executes the `default` lifecycle phases from the beginning **up to and including `package`**, and **stops before `verify`, `install`, and `deploy`**:
- **`validate`**: Checks that the project structure and `pom.xml` are valid.
- **`compile`**: Compiles main source code into `target/classes` (along with any intermediate resource/source steps).
- **`test`**: Compiles test code and runs unit tests.
- **`package`**: Packages the compiled code and resources into a distributable artifact (such as a `.jar` or `.war`) in `target/`.
- **Not covered by `package`:** `verify` (integration/verification checks), `install` (installing the artifact into the local `~/.m2` repository), and `deploy` (uploading the artifact to a remote repository).

### What `pmd:pmd` Covers and Which Phase It Belongs To
`pmd:pmd` is a **plugin goal** (`pmd` goal of `maven-pmd-plugin`), **not** a phase inside `validate -> compile -> test -> package -> verify -> install -> deploy`:
- **What it covers:** Scans Java source code against PMD rules (such as unused variables, dead code, or overly complex code) and generates the PMD report (such as `target/pmd.xml` when configured).
- **Lifecycle/phase binding:** By default, the `pmd` goal is bound to the **`site` phase** of Maven's **`site` lifecycle** (for project documentation/reports), rather than the `default` build/packaging lifecycle.
- **Direct execution (`mvn pmd:pmd`):** Runs static analysis directly without running `package`, `verify`, `install`, or `deploy`.

---

## Recommended CI Flow: `pmd` -> `package` (and What Sits Between Them)

In a real-world CI/CD pipeline, **static code analysis (`pmd`) runs BEFORE `package`** so the pipeline fails fast on code quality issues before spending time running full tests or creating a deployable artifact.

### Full End-to-End CI Sequence

```text
1. Checkout Code (Git)
        |
        v
2. clean (Optional: removes old target/ build files)
        |
        v
3. compile (Compiles Java source code — catches syntax errors & helps PMD resolve types)
        |
        v
4. pmd:pmd / pmd:check (Static Code Analysis — checks code quality rules)
        |
        v
5. test (Runs Unit Tests — verifies application logic)
        |
        v
6. package (Bundles compiled code into .jar / .war in target/)
```

### Key Notes on the Flow
- **`pmd:pmd` vs `pmd:check`:**
  - `pmd:pmd` generates the XML/HTML report (`target/pmd.xml`) without failing the Maven build by itself (Jenkins Warnings plugin can evaluate the report and set build status).
  - `pmd:check` runs `pmd:pmd` and automatically fails the Maven build if violations exceed configured thresholds.
- **What comes after `package`:** In a complete delivery pipeline, `package` is followed by `verify` (integration tests), `install` / `deploy` (publishing to an artifact repository like Nexus/Artifactory), or building a container image.

---

## Prerequisites & Plugins

### Required Jenkins Plugins
Install the following plugins from **Manage Jenkins** > **Plugins** > **Available plugins**:
- **Git** (for cloning the repository)
- **Maven Integration** / **Invoke top-level Maven targets** support
- **Warnings Next Generation** (provides **Record compiler warnings and static analysis results** with PMD support)
- **Stage View** (provides the stage/pipeline view visualization in Jenkins)

### Global Tool Configuration (Maven)
Before running the jobs:
1. Go to **Manage Jenkins** > **Tools**.
2. Under **Maven installations**, click **Add Maven**.
3. Set **Name** to `maven`.
4. Check **Install automatically** (choose the desired Maven version if needed).
5. Click **Save**.

---

## Job 1: `JenkinsMavenIntegration` (Build & Package)

### Setup
1. Open the Jenkins Dashboard and click **New Item**.
2. Enter name: `JenkinsMavenIntegration`.
3. Select **Freestyle project** and click **OK**.

### Configuration
- **Source Code Management:**
  - Select **Git**.
  - **Repository URL:** `https://github.com/dillibabugs/DevOpsCodeDemo-maven.git`
  - **Branch Specifier:** `*/master` (or `master`)
    
    <img width="1236" height="779" alt="image" src="https://github.com/user-attachments/assets/cfd17437-0e5c-49aa-86a6-ef153978923b" />

- **Build Steps:**
  - Click **Add build step** > **Invoke top-level Maven targets**.
  - **Maven Version:** `maven`
  - **Goals:** `package` (runs `default` lifecycle phases through `package` and creates the artifact in `target/`)
- Click **Save**, then click **Build Now** and verify **Console Output**.

<img width="1287" height="617" alt="image" src="https://github.com/user-attachments/assets/f82f36d3-d54f-4f5e-a576-aba91b14275a" />


---

## Job 2: `JenkinsMavenIntegrationCodeReview` (PMD Static Analysis)

### Setup
1. Click **New Item** on the Jenkins Dashboard.
2. Enter name: `JenkinsMavenIntegrationCodeReview`.
3. Select **Freestyle project** and click **OK**.

### Configuration
- **Source Code Management:**
  - Select **Git**.
  - **Repository URL:** `https://github.com/dillibabugs/DevOpsCodeDemo-maven.git`
  - **Branch Specifier:** `*/master` (or `master`)
- **Build Steps:**
  - Click **Add build step** > **Invoke top-level Maven targets**.
  - **Maven Version:** `maven`
  - **Goals:** `pmd:pmd` (runs PMD static code analysis and writes the report)
 
<img width="1161" height="439" alt="image" src="https://github.com/user-attachments/assets/166365b4-1880-4a1c-900d-af825e1955bc" />


- **Post-build Actions:**
  - Click **Add post-build action** > **Record compiler warnings and static analysis results**.
  - **Tool:** `PMD`
  - **Report File Pattern:** `**/pmd.xml`
- Click **Save**, then click **Build Now** and review the PMD analysis report and **Console Output**.

<img width="1253" height="852" alt="image" src="https://github.com/user-attachments/assets/318354e5-c9fb-4a66-923a-262896760479" />


---

## Job 3: `JenkinsMavenIntegrationDownstream` (PMD + Trigger Downstream Job)

### Setup
1. Click **New Item** on the Jenkins Dashboard.
2. Enter name: `JenkinsMavenIntegrationDownstream`.
3. Select **Freestyle project** and click **OK**.

### Configuration
- **Source Code Management:**
  - Select **Git**.
  - **Repository URL:** `https://github.com/dillibabugs/DevOpsCodeDemo-maven.git`
  - **Branch Specifier:** `*/master` (or `master`)
- **Build Steps:**
  - Click **Add build step** > **Invoke top-level Maven targets**.
  - **Maven Version:** `maven`
  - **Goals:** `pmd:pmd`
- **Post-build Actions:**
  - Click **Add post-build action** > **Build other projects**.
  - **Projects to build:** `JenkinsMavenIntegration`
  - **Trigger condition:** Select **Trigger only if build is stable** (other options: *Trigger even if the build is unstable*, *Trigger even if the build fails*).
- Click **Save**, then click **Build Now** and verify that `JenkinsMavenIntegration` is triggered automatically when the build is stable.

<img width="1295" height="891" alt="image" src="https://github.com/user-attachments/assets/6fa86fb6-89e6-45bb-8ace-6a9252925bc5" />


---

## Sequential Downstream Flow (`clean` -> `compile` -> `pmd:pmd` -> `test` -> `package`)

To run each stage as its own Freestyle job in order (`clean` -> `compile` -> `pmd:pmd` -> `test` -> `package`), create **5 Freestyle jobs** and chain them using **Post-build Actions** > **Build other projects** with **Trigger only if build is stable**.

> **Practical Note:** Each Freestyle job gets its own workspace directory by default. Running `clean` in Job A and `compile` in Job B in separate workspaces works for learning sequential chaining, though in real builds you typically run `mvn clean compile pmd:pmd test package` together or use a Pipeline job so `target/` files stay in a single workspace.

### Downstream Chain Overview

| Order | Job Name | Maven Goal | Post-build Action (Next Job) |
| :--- | :--- | :--- | :--- |
| 1 | `Flow_01_Clean` | `clean` | Trigger `Flow_02_Compile` (only if stable) |
| 2 | `Flow_02_Compile` | `compile` | Trigger `Flow_03_PMD` (only if stable) |
| 3 | `Flow_03_PMD` | `pmd:pmd` | Record PMD (`**/pmd.xml`) + Trigger `Flow_04_Test` (only if stable) |
| 4 | `Flow_04_Test` | `test` | Trigger `Flow_05_Package` (only if stable) |
| 5 | `Flow_05_Package` | `package` | None (final packaging job) |

### Downstream Job 1: `Flow_01_Clean`

#### Setup
1. Click **New Item** on the Jenkins Dashboard.
2. Enter name: `Flow_01_Clean`.
3. Select **Freestyle project** and click **OK**.

#### Configuration
- **Source Code Management:**
  - Select **Git**.
  - **Repository URL:** `https://github.com/dillibabugs/DevOpsCodeDemo-maven.git`
  - **Branch Specifier:** `*/master` (or `master`)
- **Build Steps:**
  - Click **Add build step** > **Invoke top-level Maven targets**.
  - **Maven Version:** `maven`
  - **Goals:** `clean`
- **Post-build Actions:**
  - Click **Add post-build action** > **Build other projects**.
  - **Projects to build:** `Flow_02_Compile`
  - **Trigger condition:** Select **Trigger only if build is stable**.
- Click **Save**, then click **Build Now** to start the chain and verify `Flow_02_Compile` is triggered.

### Downstream Job 2: `Flow_02_Compile`

#### Setup
1. Click **New Item** on the Jenkins Dashboard.
2. Enter name: `Flow_02_Compile`.
3. Select **Freestyle project** and click **OK**.

#### Configuration
- **Source Code Management:**
  - Select **Git**.
  - **Repository URL:** `https://github.com/dillibabugs/DevOpsCodeDemo-maven.git`
  - **Branch Specifier:** `*/master` (or `master`)
- **Build Steps:**
  - Click **Add build step** > **Invoke top-level Maven targets**.
  - **Maven Version:** `maven`
  - **Goals:** `compile`
- **Post-build Actions:**
  - Click **Add post-build action** > **Build other projects**.
  - **Projects to build:** `Flow_03_PMD`
  - **Trigger condition:** Select **Trigger only if build is stable**.
- Click **Save** (this job is triggered automatically after `Flow_01_Clean` succeeds).

### Downstream Job 3: `Flow_03_PMD`

#### Setup
1. Click **New Item** on the Jenkins Dashboard.
2. Enter name: `Flow_03_PMD`.
3. Select **Freestyle project** and click **OK**.

#### Configuration
- **Source Code Management:**
  - Select **Git**.
  - **Repository URL:** `https://github.com/dillibabugs/DevOpsCodeDemo-maven.git`
  - **Branch Specifier:** `*/master` (or `master`)
- **Build Steps:**
  - Click **Add build step** > **Invoke top-level Maven targets**.
  - **Maven Version:** `maven`
  - **Goals:** `pmd:pmd`
- **Post-build Actions:**
  - Click **Add post-build action** > **Record compiler warnings and static analysis results**.
    - **Tool:** `PMD`
    - **Report File Pattern:** `**/pmd.xml`
  - Click **Add post-build action** > **Build other projects**.
    - **Projects to build:** `Flow_04_Test`
    - **Trigger condition:** Select **Trigger only if build is stable**.
- Click **Save** (this job is triggered automatically after `Flow_02_Compile` succeeds).

### Downstream Job 4: `Flow_04_Test`

#### Setup
1. Click **New Item** on the Jenkins Dashboard.
2. Enter name: `Flow_04_Test`.
3. Select **Freestyle project** and click **OK**.

#### Configuration
- **Source Code Management:**
  - Select **Git**.
  - **Repository URL:** `https://github.com/dillibabugs/DevOpsCodeDemo-maven.git`
  - **Branch Specifier:** `*/master` (or `master`)
- **Build Steps:**
  - Click **Add build step** > **Invoke top-level Maven targets**.
  - **Maven Version:** `maven`
  - **Goals:** `test`
- **Post-build Actions:**
  - Click **Add post-build action** > **Build other projects**.
  - **Projects to build:** `Flow_05_Package`
  - **Trigger condition:** Select **Trigger only if build is stable**.
- Click **Save** (this job is triggered automatically after `Flow_03_PMD` succeeds).

### Downstream Job 5: `Flow_05_Package`

#### Setup
1. Click **New Item** on the Jenkins Dashboard.
2. Enter name: `Flow_05_Package`.
3. Select **Freestyle project** and click **OK**.

#### Configuration
- **Source Code Management:**
  - Select **Git**.
  - **Repository URL:** `https://github.com/dillibabugs/DevOpsCodeDemo-maven.git`
  - **Branch Specifier:** `*/master` (or `master`)
- **Build Steps:**
  - Click **Add build step** > **Invoke top-level Maven targets**.
  - **Maven Version:** `maven`
  - **Goals:** `package`
- **Post-build Actions:**
  - None (this is the final job in the 5-job chain).
- Click **Save** (this job is triggered automatically after `Flow_04_Test` succeeds).

---

## Jenkins Jobs Execution Flow

```text
GitHub (DevOpsCodeDemo-maven - master)
        |
        +---> [Standalone & 2-Job Chain]
        |       |
        |       +---> Job 1: JenkinsMavenIntegration (mvn package)
        |       |
        |       +---> Job 2: JenkinsMavenIntegrationCodeReview (mvn pmd:pmd + Warnings report)
        |       |
        |       +---> Job 3: JenkinsMavenIntegrationDownstream (mvn pmd:pmd)
        |                       |
        |                       +--- [If Stable] ---> Triggers JenkinsMavenIntegration
        |
        +---> [5-Job Sequential Downstream Chain]
                |
                v
          Flow_01_Clean (mvn clean)
                | [If Stable]
                v
          Flow_02_Compile (mvn compile)
                | [If Stable]
                v
          Flow_03_PMD (mvn pmd:pmd + Warnings report)
                | [If Stable]
                v
          Flow_04_Test (mvn test)
                | [If Stable]
                v
          Flow_05_Package (mvn package)
```
