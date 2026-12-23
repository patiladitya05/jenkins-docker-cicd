# Automated CI/CD Pipeline Using Jenkins and Docker

An end-to-end automated CI/CD pipeline that builds, containerizes, publishes, and deploys a web application using **Jenkins**, **Docker**, **Docker Hub**, and **GitHub** on **Ubuntu/Linux**.

---

## Project Overview

Whenever new code is pushed to GitHub, Jenkins automatically detects the change, pulls the latest code, builds a Docker image, pushes it to Docker Hub, and deploys the updated container.

### Workflow
1. Developer pushes application code to GitHub.
2. Jenkins automatically detects the change (via GitHub Webhook or Poll SCM).
3. Jenkins pulls the latest code from the repository.
4. Jenkins builds a Docker image using the `Dockerfile`.
5. Jenkins pushes the tagged image to Docker Hub.
6. Jenkins stops any old container and deploys the updated container.
7. Verify the live application is running.

---

## Tech Stack
- **OS:** Linux / Ubuntu
- **Source Control:** Git & GitHub
- **CI/CD Tool:** Jenkins
- **Containerization:** Docker & Docker Hub
- **Cloud (Optional):** AWS EC2

---

## Repository Structure

```text
jenkins-docker-cicd/
│
├── app/
│   └── index.html        # Web application file
│
├── Dockerfile            # Instructions to build the Docker image
├── Jenkinsfile           # Declarative CI/CD pipeline definition
└── README.md             # Project documentation
```

---

## Prerequisites
- Ubuntu/Linux server (or AWS EC2 instance)
- Git, Jenkins, and Docker installed
- A GitHub account and repository
- A Docker Hub account

---

## Setup & Configuration

### 1. Clone the Repository
```bash
git clone [https://github.com/patiladitya05/jenkins-docker-cicd.git](https://github.com/patiladitya05/jenkins-docker-cicd.git)
cd jenkins-docker-cicd
```

### 2. Configure Jenkins Credentials
1. Go to **Jenkins Dashboard** → **Manage Jenkins** → **Credentials**.
2. Add your **Docker Hub** username (`adityadckr`) and password/access token with an ID (e.g., `dockerhub-creds`).

### 3. Create the Pipeline Job
1. Click **New Item** → Enter a name → Select **Pipeline** → Click **OK**.
2. Under **Build Triggers**, enable **GitHub hook trigger for GITScm polling** (or **Poll SCM**).
3. Under **Pipeline**, set **Definition** to **Pipeline script from SCM**.
4. Choose **Git**, paste your repository URL, and specify the branch (`main`).
5. Ensure the **Script Path** is set to `Jenkinsfile`, then click **Save**.

### 4. Run the Pipeline
- Push a change to `app/index.html` or click **Build Now** in Jenkins.
- Check the **Stage View** and **Console Output** to confirm all stages succeed.

### 5. Verify Deployment
Open your browser and visit:
```text
http://<server-ip>:<port>
```
Or check the running container from the terminal:
```bash
docker ps
```

---

## Screenshots

### 1. AWS EC2 Instance & Security Group
![AWS EC2 Instance](screenshots/AWS-EC2-instance.png)

### 2. Jenkins Pipeline Stage View
![Jenkins Pipeline](screenshots/Jenkins-pipeline.png)

### 3. Docker Hub Repository
![Docker Hub](screenshots/docker-hub.png)

### 4. Live Application (Initial Deployment)
![Live App v1](screenshots/live-app-v1.png)

### 5. Live Application (After Automated CI/CD Update)
![Live App v2](screenshots/live-app-v2.png)

---

## Author
- **GitHub:** [@patiladitya05](https://github.com/patiladitya05)
- **Docker Hub:** [adityadckr](https://hub.docker.com/u/adityadckr)
