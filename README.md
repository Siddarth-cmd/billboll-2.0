# DevOps Lab — Experiments 6 and 7

## Experiment 6 — Infrastructure as Code using Terraform

Prerequisites: Terraform and Docker Desktop (running).

### 1. Check and create project

```cmd
terraform -version
docker --version
docker ps
cd /d "C:\Users\LENOVO\OneDrive\Documents\Desktop"
mkdir TerraformLab
cd TerraformLab
notepad main.tf
```

### 2. main.tf

```hcl
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
    }
  }
}

provider "docker" {}

resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = false
}

resource "docker_container" "nginx" {
  name  = "nginx_server"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = 8000
  }
}
```

### 3. Create infrastructure

```cmd
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Enter `yes`.

```cmd
docker ps
start http://localhost:8000
terraform state list
terraform show
```

Expected: 2 added, 0 changed, 0 destroyed; Welcome to nginx!

### 4. Modify infrastructure

```cmd
notepad main.tf
```

Change `external = 8000` to `external = 8070` and save.

```cmd
terraform fmt
terraform validate
terraform plan
terraform apply
```

Enter `yes`.

```cmd
docker ps
start http://localhost:8070
```

Expected: 1 added, 0 changed, 1 destroyed.

### 5. Destroy infrastructure

```cmd
terraform destroy
```

Enter `yes`.

```cmd
docker ps
terraform state list
```

Expected: 2 destroyed. No managed resources remain.

Optional cleanup, only after successful destruction:

```cmd
cd ..
rmdir /s /q TerraformLab
```

---

## Experiment 7 — Continuous Integration using Jenkins

Prerequisites: Git, GitHub, Jenkins, Java JDK and Pinggy (SSH). Jenkins plugins: Git, GitHub, Pipeline.

### 1. Check and start Jenkins

```cmd
git --version
java -version
javac -version
ssh -V
```

Administrator CMD:

```cmd
net start Jenkins
```

Open http://localhost:8080.

### 2. Create a new GitHub repository

Open https://github.com/new. Name: `devops7`, Public, no README, no .gitignore, no license.

Normal CMD:

```cmd
cd /d "C:\Users\LENOVO\OneDrive\Documents\Desktop"
mkdir devops7
cd devops7
notepad Main.java
```

### 3. Main.java

```java
public class Main {
    public static void main(String[] args) {
        int a = 10, b = 20;
        int sum = a + b;

        if (sum != 30)
            throw new AssertionError("Test Failed");

        System.out.println("Sum = " + sum);
        System.out.println("Test Passed");
    }
}
```

Save and close.

### 4. Jenkinsfile

```cmd
type nul > Jenkinsfile
notepad Jenkinsfile
```

```groovy
pipeline {
    agent any
    options {
        skipDefaultCheckout()
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                bat 'javac Main.java'
            }
        }
        stage('Test') {
            steps {
                bat 'java Main'
            }
        }
    }
    post {
        success {
            echo 'Pipeline Successful'
        }
        failure {
            echo 'Pipeline Failed'
        }
    }
}
```

Save and close. Filename must be `Jenkinsfile`, not `Jenkinsfile.txt`.

### 5. Push to GitHub

```cmd
dir /b
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/Siddarth-cmd/devops7.git
git push -u origin main
```

### 6. Jenkins configuration

- New Item: Jenkins-Experiment-7
- Type: Pipeline
- Trigger: GitHub hook trigger for GITScm polling
- Definition: Pipeline script from SCM
- SCM: Git
- Repository URL: https://github.com/Siddarth-cmd/devops7.git
- Credentials: None (public repo)
- Branch: `*/main`
- Script Path: `Jenkinsfile`
- Apply → Save → Build Now → Console Output

Expected: Sum = 30, Test Passed, Finished: SUCCESS.

### 7. Start Pinggy (new CMD)

```cmd
ssh -p 443 -R0:localhost:8080 free.pinggy.io
```

Keep this CMD open.

### 8. GitHub webhook

Repository → Settings → Webhooks → Add webhook.

- Payload URL: `https://YOUR-PINGGY-URL/github-webhook/` (use actual generated HTTPS URL)
- Content type: application/json
- SSL verification: Enable
- Events: Just the push event
- Active: Checked

Add webhook. Check Recent Deliveries.

### 9. Modify Java program

```cmd
notepad Main.java
```

```java
public class Main {
    public static void main(String[] args) {
        int a = 50, b = 50;
        int sum = a + b;

        if (sum != 100)
            throw new AssertionError("Test Failed");

        System.out.println("Sum = " + sum);
        System.out.println("Test Passed");
    }
}
```

Save and close.

### 10. Trigger automatic build

```cmd
git add .
git commit -m "Updated Java program"
git push
```

Jenkins → Latest Build → Console Output. Do not click Build Now.

```text
Started by GitHub push by Siddarth-cmd
Sum = 100
Test Passed
Pipeline Successful
Finished: SUCCESS
```

### 11. Repeat automatic build

```cmd
git commit --allow-empty -m "Webhook test"
git push
```

Keep Jenkins authentication enabled. Close Pinggy with Ctrl+C after the experiment. If the tunnel disconnects, restart it and update the webhook URL.
