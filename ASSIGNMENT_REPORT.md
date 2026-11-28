# Practical Report — Automate a Login Page Using Selenium WebDriver, Java, Git and Jenkins

**Website under test:** https://www.saucedemo.com/
**Credentials:** `standard_user` / `secret_sauce`
**Expected result:** Successful login and the **Products** page is displayed.

---

## 1. Aim

Create a Selenium Java automation project with Maven, upload it to GitHub using Git,
and configure Jenkins on macOS to fetch the code from GitHub and run the login test
automatically.

## 2. Software used

| Software | Purpose |
|---|---|
| IntelliJ IDEA | Write Java Selenium code |
| JDK 21 | Compile and execute Java (Jenkins service) |
| Maven 3.10.2 | Manage dependencies and run tests |
| Google Chrome 144 | Headless browser automation |
| Git 2.56 / GitHub | Version control and source storage |
| Jenkins LTS 2.580.3 | Automate test execution |
| JUnit 5 + Selenium 4.27 | Test framework and browser driver |

Homebrew prefix on this Mac (Apple Silicon): `/opt/homebrew`.

## 3. Project structure

```
SeleniumJenkinsDemo
├── .gitignore
├── Jenkinsfile
├── pom.xml
└── src
    └── test
        └── java
            └── LoginTest.java
```

## 4. Step 1 — Install the required software (macOS Terminal)

```bash
brew install openjdk@21
brew install maven
brew install git
brew install --cask google-chrome
brew install jenkins-lts
```

Verify:

```bash
java -version
mvn -version
git --version
```

## 5. Step 2 — Create the Maven project

In IntelliJ IDEA: **New Project → Maven → JDK 21**

| Field | Value |
|---|---|
| Name | `SeleniumJenkinsDemo` |
| GroupId | `com.testing` |
| ArtifactId | `SeleniumJenkinsDemo` |
| Language | Java |
| Build system | Maven |

The same layout was created on disk at `~/IdeaProjects/SeleniumJenkinsDemo`.

## 6. Step 3 — Add Selenium and JUnit dependencies (`pom.xml`)

Key dependencies:

```xml
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-java</artifactId>
    <version>4.27.0</version>
</dependency>
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.11.4</version>
    <scope>test</scope>
</dependency>
```

Build plugin: `maven-surefire-plugin` 3.5.2.
Compiler source/target: Java 21; encoding UTF-8.
After editing `pom.xml`, click the **Maven reload** icon in IntelliJ.

## 7. Step 4 — Write the Selenium test (`LoginTest.java`)

The test:

1. Opens Chrome in headless mode (`--headless=new`, window size 1366x768).
2. Opens `https://www.saucedemo.com/`.
3. Enters `standard_user` and `secret_sauce`.
4. Clicks the login button.
5. Waits for the Products page and asserts its title equals `"Products"`.
6. Closes the browser in `@AfterEach`.

> **Practical fix:** an explicit `WebDriverWait` (10 seconds) is used before reading
> the `.title` element. Without it the test can run before the new page renders and
> fails with `NoSuchElementException` — a common race condition in browser tests.

## 8. Step 5 — Run the test locally (before Jenkins)

```bash
cd ~/IdeaProjects/SeleniumJenkinsDemo
mvn clean test
```

Result:

```
Login Test Passed!
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

## 9. Step 6 — Upload the project to GitHub

```bash
cd ~/IdeaProjects/SeleniumJenkinsDemo
git init -b main
git add .
git commit -m "Add Selenium login automation test"
gh repo create SeleniumJenkinsDemo --public \
  --description "Selenium WebDriver login automation tested with Jenkins CI on macOS"
git remote add origin https://github.com/vijaykarthiktk/SeleniumJenkinsDemo.git
git push -u origin main
```

Repository: **https://github.com/vijaykarthiktk/SeleniumJenkinsDemo**

`.gitignore` excludes `target/`, `.idea/`, `*.iml` and `.DS_Store`.

## 10. Step 7 — Configure Jenkins on macOS

1. Install suggested plugins / required plugins: **Git**, **Pipeline**, **JUnit**.
2. **New Item → `Selenium-GitHub-Test` → Pipeline → OK**.
3. Pipeline definition: **Pipeline script from SCM**
   - SCM: **Git**
   - Repository URL: `https://github.com/vijaykarthiktk/SeleniumJenkinsDemo.git`
   - Branch Specifier: `*/main`
   - Script Path: `Jenkinsfile`
4. `Jenkinsfile` in the repository root contains three stages:
   - **Checkout GitHub Code** — `checkout scm`
   - **Check Java and Maven** — exports `JAVA_HOME` from Homebrew openjdk@21 and prints versions
   - **Execute Selenium Tests** — `mvn clean test`
   - `post { always { junit ... } }` publishes the JUnit report from `target/surefire-reports/*.xml`
5. Commit and push the pipeline file:

```bash
git add .
git commit -m "Add Jenkins pipeline"
git push
```

*Note on this Mac:* the service was started with `-Djenkins.install.runSetupWizard=false`
so the job could be created from the Jenkins CLI/API, and the Jenkins URL was set to
`http://localhost:8080/`.

## 11. Step 8 — Execute the Jenkins job

Open **http://localhost:8080 → Selenium-GitHub-Test → Build Now**, then check
**Console Output**.

Result (Jenkins build #1):

```
Checkout GitHub Code  - SUCCESS
Check Java and Maven  - SUCCESS  (OpenJDK 21.0.13.1, Maven 3.10.2)
Execute Selenium Tests - SUCCESS
Login Test Passed!
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
Finished: SUCCESS
```
Jenkins JUnit report: **1 passed, 0 failed, 0 skipped**.

## 12. Step 9 — What happened

| Tool | Work performed |
|---|---|
| IntelliJ IDEA | Created the Selenium Java code |
| Selenium | Automated the browser login |
| Maven | Managed dependencies and executed tests |
| Git | Tracked project changes |
| GitHub | Stored the project source code |
| Jenkins | Downloaded the code and executed the tests |
| JUnit | Displayed the test execution results |

**Learning outcome:** Jenkins fetches the latest committed code from GitHub and runs
the Selenium test automatically, without opening IntelliJ or running the test manually.

## 13. Evaluation mapping (4 marks)

| Activity | Marks | Status |
|---|---|---|
| Create Selenium Maven project and login test | 1 | Done |
| Upload project to GitHub using Git | 1 | Done |
| Configure Jenkins with GitHub repository | 1 | Done |
| Execute test and display Jenkins result | 1 | Done |
