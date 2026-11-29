# Selenium login test with Jenkins

*Vijaykarthik T K · Roll 150096724008*  
*Practical record · macOS · 28 November 2026*

The task was to automate the login check for https://www.saucedemo.com/ with Selenium and Java, store the project on GitHub, and have Jenkins pull the code and run the test. The credentials used were `standard_user` / `secret_sauce`; the check passes when the Products page is displayed after login.

## Environment

Installed with Homebrew on this Mac (Apple Silicon, prefix `/opt/homebrew`): openjdk@21, Maven 3.10.2, Git 2.56, Google Chrome 144 and Jenkins LTS 2.580.3. IntelliJ IDEA 2026.3 was used to write the code.

## Project

A Maven project was created in IntelliJ with name `SeleniumJenkinsDemo`, groupId `com.testing` and JDK 21. The `pom.xml` adds Selenium 4.27.0, JUnit Jupiter 5.11.4 (test scope) and Surefire 3.5.2:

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

## Test code

One test class, `src/test/java/LoginTest.java`:

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;
import java.time.Duration;
import static org.junit.jupiter.api.Assertions.assertEquals;

public class LoginTest {

    WebDriver driver;

    @BeforeEach
    public void setup() {
        ChromeOptions options = new ChromeOptions();
        options.addArguments("--headless=new");
        options.addArguments("--window-size=1366,768");
        driver = new ChromeDriver(options);
    }

    @Test
    public void testLogin() {
        driver.get("https://www.saucedemo.com/");
        driver.findElement(By.id("user-name")).sendKeys("standard_user");
        driver.findElement(By.id("password")).sendKeys("secret_sauce");
        driver.findElement(By.id("login-button")).click();

        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
        String actualTitle = wait.until(
                ExpectedConditions.visibilityOfElementLocated(By.className("title"))
        ).getText();

        assertEquals("Products", actualTitle);
        System.out.println("Login Test Passed!");
    }

    @AfterEach
    public void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
}
```

The explicit wait matters here: the Products element is created after the page changes, so reading it immediately after the click can fail with `NoSuchElementException`.

![Products page after a successful login](screenshots/products-page.png)

## Local run

```
$ cd ~/IdeaProjects/SeleniumJenkinsDemo
$ mvn clean test

Login Test Passed!
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

## GitHub

```
$ git init -b main
$ git add .
$ git commit -m "Add Selenium login automation test"
$ gh repo create SeleniumJenkinsDemo --public
$ git remote add origin https://github.com/vijaykarthiktk/SeleniumJenkinsDemo.git
$ git push -u origin main
```

Repository: https://github.com/vijaykarthiktk/SeleniumJenkinsDemo. The `.gitignore` excludes `target/`, `.idea/`, `*.iml` and `.DS_Store`.

![The project on GitHub](screenshots/github-repo.png)

## Jenkins

Jenkins was started with `-Djenkins.install.runSetupWizard=false` and the Git, Pipeline and JUnit plugins were installed. A Pipeline item named `Selenium-GitHub-Test` was created with *Pipeline script from SCM*: SCM Git, repository URL `https://github.com/vijaykarthiktk/SeleniumJenkinsDemo.git`, branch `*/main`, script path `Jenkinsfile`.

![Jenkins pipeline job with its successful builds](screenshots/jenkins-job.png)

The `Jenkinsfile` in the repository root:

```groovy
pipeline {
    agent any
    stages {
        stage('Checkout GitHub Code') {
            steps {
                checkout scm
                echo 'Source code downloaded from GitHub'
            }
        }
        stage('Check Java and Maven') {
            steps {
                sh '''
                    if [ -x /opt/homebrew/bin/brew ]; then
                        BREW=/opt/homebrew/bin/brew
                    elif [ -x /usr/local/bin/brew ]; then
                        BREW=/usr/local/bin/brew
                    else
                        echo "Homebrew not found"
                        exit 1
                    fi
                    BREW_PREFIX=$($BREW --prefix)
                    export JAVA_HOME="$BREW_PREFIX/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home"
                    export PATH="$JAVA_HOME/bin:$BREW_PREFIX/bin:$PATH"
                    java -version
                    mvn -version
                '''
            }
        }
        stage('Execute Selenium Tests') {
            steps {
                sh '''
                    BREW_PREFIX=$(/opt/homebrew/bin/brew --prefix 2>/dev/null || /usr/local/bin/brew --prefix)
                    export JAVA_HOME="$BREW_PREFIX/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home"
                    export PATH="$JAVA_HOME/bin:$BREW_PREFIX/bin:$PATH"
                    mvn clean test
                '''
            }
        }
    }
    post {
        always {
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/*.xml'
        }
    }
}
```

## Build result

Build #2, from Console Output at http://localhost:8080:

```
Checkout GitHub Code   - SUCCESS
Check Java and Maven   - SUCCESS   (OpenJDK 21.0.13.1, Maven 3.10.2)
Execute Selenium Tests - SUCCESS

Login Test Passed!
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
Finished: SUCCESS

JUnit report: 1 passed, 0 failed, 0 skipped
```

![Console output of build #2: test passed, build finished with SUCCESS](screenshots/jenkins-console-result.png)

![JUnit report in Jenkins: 1 test, 0 failures, 0 skipped](screenshots/jenkins-test-report.png)

Jenkins now fetches the committed code from GitHub and runs the login test without opening IntelliJ.
