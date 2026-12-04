# Jenkins + SonarQube + Docker CI/CD Pipeline

> A containerised CI/CD setup that scans a React app with SonarQube, builds a Docker image, pushes it to Docker Hub and deploys it to an AWS EC2 instance over SSH — with email notifications on every run.

[![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![SonarQube](https://img.shields.io/badge/Quality-SonarQube-4E9BCD?logo=sonarqube&logoColor=white)](https://www.sonarsource.com/products/sonarqube/)
[![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![AWS EC2](https://img.shields.io/badge/Deploy-AWS%20EC2-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/ec2/)

---

## What this project demonstrates

- Running **Jenkins** and **SonarQube** side by side with **Docker Compose** on a shared network
- A custom **Jenkins inbound agent** image with Docker, Node.js and `sonar-scanner` baked in
- A **declarative Jenkinsfile** that checks out code from two repositories (application + deployment)
- **Static code analysis** and a **Quality Gate** step with SonarQube
- **Versioned Docker images** (`:BUILD_NUMBER` and `:latest`) pushed to Docker Hub
- **Zero-touch deployment** to an EC2 host over SSH using Jenkins credentials (no secrets in code)
- **HTML email notifications** for success and failure

---

## Architecture

```mermaid
flowchart LR
    Dev["👨‍💻 Developer"] -->|git push| GH["GitHub"]

    subgraph Host["Docker host (docker-compose)"]
        J["Jenkins Controller<br/>:8080"]
        A["Jenkins Agent<br/>(Docker + Node + sonar-scanner)"]
        S["SonarQube<br/>:9000"]
    end

    GH -->|checkout| A
    J -->|schedules build| A
    A -->|code analysis| S
    A -->|docker push| DH["🐳 Docker Hub"]
    A -->|SSH deploy| EC2["AWS EC2<br/>(Docker container :80)"]
    DH -->|docker pull| EC2
    J -->|email| Mail["📧 Notifications"]
```

## Pipeline stages

| # | Stage | What happens |
|---|---|---|
| 1 | Clean Workspace | Start every build from a clean directory |
| 2 | Checkout Application | Clone the React app from [`terraform-ansible-aws-deployment`](https://github.com/hawkhanandev/terraform-ansible-aws-deployment) |
| 3 | Checkout Deployment | Clone this repository (pipeline + infra files) |
| 4 | Verify Checkout | List checked-out files as a sanity check |
| 5 | SonarQube Analysis | Run `sonar-scanner` against `app/src` |
| 6 | Quality Gate | Wait for SonarQube's verdict (reported, non-blocking) |
| 7 | Docker Build | Multi-stage build → image tagged `:BUILD_NUMBER` and `:latest` |
| 8 | Push to Docker Hub | Log in with Jenkins credentials and push both tags |
| 9 | Deploy to AWS EC2 | SSH in, pull the new image, replace the running container |
| 10 | Verify Deployment | Confirm the container is running on the server |

---

## Repository structure

```
.
├── Jenkinsfile          # Declarative pipeline (10 stages + email notifications)
├── docker-compose.yml   # Jenkins controller + SonarQube on a shared network
└── agent/
    └── Dockerfile       # Custom Jenkins inbound agent (Docker, Node.js, sonar-scanner)
```

## Getting started

### Prerequisites
- Docker and Docker Compose
- A Docker Hub account
- An EC2 instance (Ubuntu) with Docker installed and port 80 open

### 1. Start Jenkins and SonarQube

```bash
docker network create assignment6-net
docker compose up -d
```

- Jenkins → http://localhost:8080
- SonarQube → http://localhost:9000 (default login `admin` / `admin`)

### 2. Build and connect the agent

```bash
docker build -t jenkins-agent ./agent
```

In Jenkins, create a node with the label `assignment6-agent`, then run the agent container on the same network with the secret Jenkins shows you. Mount `/var/run/docker.sock` so the agent can build images.

### 3. Configure Jenkins

| Setting | Value |
|---|---|
| SonarQube server name | `SonarQube` |
| Credential `dockerhub-credentials` | Username + Docker Hub access token |
| Credential `ec2-ssh-credentials` | SSH username `ubuntu` + private key |
| Plugins | SonarQube Scanner, SSH Agent, Email Extension, Workspace Cleanup |

Set `EC2_SERVER_IP` in the `Jenkinsfile` to your server's IP, then create a Pipeline job pointing at this repository.

---

## Security notes

- Docker Hub and SSH credentials live only in the Jenkins credential store.
- Passwords are piped to `docker login --password-stdin` rather than passed on the command line.

## What I'd improve next

- Make the Quality Gate blocking (`abortPipeline: true`) once the codebase passes
- Trigger builds with a GitHub webhook instead of manual runs
- Move `EC2_SERVER_IP` into a Jenkins parameter or credential
- Replace SSH deployment with Ansible for repeatable server configuration
