# DevOps Lab — Experiments 6, 7 and 10

## Experiment 6 — Infrastructure as Code using Terraform

Prerequisites: Terraform and Docker Desktop (running).

### 1. Check and create project

```cmd
terraform -version
docker --version
docker ps
cd /d "%USERPROFILE%"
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
cd /d "%USERPROFILE%"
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

---

## Experiment 10 — Automated Docker Image Lifecycle using Jenkins

### 1. Prerequisites and local registry

Start Docker Desktop in Linux container mode. Start Jenkins from Administrator CMD if needed: `net start Jenkins`.

```cmd
docker --version
docker ps
python --version
git --version
docker run -d -p 5000:5000 --restart=always --name local-registry registry:2
start http://localhost:5000/v2/_catalog
```

If the registry already exists, use `docker start local-registry` instead.

### 2. Create project

Create an empty public repository named `devops10` at https://github.com/new (no README, license or .gitignore). Use your own GitHub username in the commands if different.

```cmd
cd /d "%USERPROFILE%"
mkdir devops10
cd devops10
notepad app.py
```

### 3. app.py

```python
from flask import Flask
import os

app = Flask(__name__)

@app.route("/")
def home():
    version = os.getenv("APP_VERSION", "v1.0")
    return f"<h1>Hello Students! Running Container Build: {version}</h1>"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

Save and close Notepad.

### 4. Dockerfile

```cmd
type nul > Dockerfile
notepad Dockerfile
```

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir flask
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```

### 5. Jenkinsfile (portable Windows version)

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
    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"
    }
    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }
        stage('2. Application Build & Test') {
            steps {
                bat 'python -m py_compile app.py'
            }
        }
        stage('3. Build & Tag Docker Image') {
            steps {
                bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
            }
        }
        stage('4. Push Image to Registry') {
            steps {
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
            }
        }
    }
    post {
        success {
            echo "Pipeline succeeded!"
        }
        failure {
            echo "Pipeline failed!"
        }
    }
}
```

Save and close. This version assumes Python and Docker are accessible to Jenkins. See PATH troubleshooting below if needed.

### 6. Push to GitHub

```cmd
dir /b
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/Siddarth-cmd/devops10.git
git push -u origin main
```

### 7. Configure Jenkins

- Open http://localhost:8080
- New Item: Jenkins-Docker-CI
- Type: Pipeline
- Definition: Pipeline script from SCM
- SCM: Git
- Repository URL: https://github.com/Siddarth-cmd/devops10.git
- Credentials: None (public repo)
- Branch: `*/main`
- Script Path: Jenkinsfile
- Save → Build Now → Console Output

Expected: Finished: SUCCESS.

### 8. Verify registry and run image

```cmd
docker images
start http://localhost:5000/v2/_catalog
start http://localhost:5000/v2/student-demo-app/tags/list
docker pull localhost:5000/student-demo-app:latest
docker run -d -p 8081:5000 --name student-app localhost:5000/student-demo-app:latest
docker ps
start http://localhost:8081
```

Expected: Hello Students! Running Container Build: v1.0.

Use `latest` or the actual successful build number (4 in the laptop practice run). Click Build Now again to generate another version tag. If `student-app` already exists from your own earlier run, remove it before recreating it.

### 9. Optional cleanup and pull verification

```cmd
docker rm -f student-app
docker rmi localhost:5000/student-demo-app:latest
docker pull localhost:5000/student-demo-app:latest
docker run -d -p 8081:5000 --name student-app localhost:5000/student-demo-app:latest
start http://localhost:8081
```

### 10. PATH troubleshooting (only if needed)

```cmd
where python
where docker
py -c "import sys; print(sys.executable)"
```

If Jenkins cannot find Python or Docker, add the actual executable directories to System Path via `sysdm.cpl` → Advanced → Environment Variables, with instructor/admin permission. Restart Jenkins from Administrator CMD:

```cmd
net stop Jenkins
net start Jenkins
```

If Docker still cannot be found, add a PATH entry inside the Jenkinsfile environment block, not in CMD. Example for a standard installation:

```groovy
PATH = "C:\\Program Files\\Docker\\Docker\\resources\\bin;${env.PATH}"
```

Laptop-specific working alternative (do not blindly use on college PCs):

```groovy
PATH = "C:\\Users\\LENOVO\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
```

After editing Jenkinsfile:

```cmd
git add Jenkinsfile
git commit -m "Fix Docker PATH"
git push
```

Build again. Docker daemon access must also be available to the Jenkins service account. No Docker Hub credentials or Pinggy are required for this local registry method. Initial image and package downloads may require internet access.
