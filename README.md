# DevSecOps CI/CD Pipeline using Jenkins, SonarQube, OWASP, Trivy, Docker & Terraform on AWS

## Project Overview

This project demonstrates a complete end-to-end DevSecOps CI/CD pipeline implementation using industry-standard DevOps and Security tools.

The pipeline automates:

* Source Code Checkout
* Static Code Analysis
* Quality Gate Validation
* Dependency Vulnerability Scanning
* Filesystem Security Scanning
* Docker Image Build
* DockerHub Push
* Container Image Vulnerability Scanning
* Automated Deployment on AWS EC2

The infrastructure was provisioned using Terraform and the entire CI/CD workflow was implemented using Jenkins Pipeline.

---

# Architecture

```text
GitHub Repository
        ↓
Jenkins Pipeline
        ↓
SonarQube Analysis
        ↓
Quality Gate Validation
        ↓
OWASP Dependency Check
        ↓
Trivy Filesystem Scan
        ↓
Docker Build
        ↓
DockerHub Push
        ↓
Trivy Image Scan
        ↓
Docker Container Deployment
        ↓
Application Live on AWS EC2
```

---

# Technologies Used

| Technology | Purpose |
|------------|---------|
| Jenkins | CI/CD Automation |
| GitHub | Source Code Management |
| SonarQube | Static Code Analysis |
| OWASP Dependency Check | Dependency Vulnerability Scanning |
| Trivy | Filesystem & Container Security Scanning |
| Docker | Containerization |
| DockerHub | Container Registry |
| Terraform | Infrastructure Provisioning |
| AWS EC2 | Cloud Infrastructure |
| NodeJS | Application Runtime |

---

# Repository Structure

```text
DevOps-Project-Swiggy/
 ├── public/
 ├── src/
 ├── package.json
 ├── package-lock.json
 ├── Dockerfile
 ├── Jenkinsfile
 ├── install.sh
 └── README.md
```

---

# Infrastructure Setup

Infrastructure was provisioned on AWS using Terraform.

## AWS Resources Created

* EC2 Instance
* Security Groups
* SSH Key Pair
* Networking Configuration

---

# Security Group Configuration

| Port | Purpose |
|------|---------|
| 22 | SSH Access |
| 8080 | Jenkins |
| 9000 | SonarQube |
| 3000 | Application Access |
| 80 | HTTP |
| 443 | HTTPS |

---

# Jenkins Pipeline Stages

## 1. Clean Workspace

Cleans old Jenkins workspace files before starting pipeline execution.

```groovy
cleanWs()
```

---

## 2. Git Checkout

Pulls latest source code from GitHub repository.

```groovy
git 'https://github.com/hhvnagasai/DevOps-Project-Swiggy.git'
```

---

## 3. SonarQube Analysis

Performs static code analysis for:

* Bugs
* Vulnerabilities
* Code Smells
* Security Hotspots

```groovy
withSonarQubeEnv('sonar-server')
```

---

## 4. Quality Gate Validation

Validates SonarQube Quality Gate before proceeding further.

```groovy
waitForQualityGate abortPipeline: false
```

---

## 5. Install Dependencies

Installs required NodeJS dependencies.

```bash
npm install
```

---

## 6. OWASP Dependency Check

Scans project dependencies for:

* CVEs
* Vulnerable Packages
* Security Risks

```groovy
dependencyCheck
```

---

## 7. Trivy Filesystem Scan

Scans project filesystem for vulnerabilities.

```bash
trivy fs .
```

---

## 8. Docker Build & Push

Builds Docker image and pushes image to DockerHub.

### Build Docker Image

```bash
docker build -t hhvnagasai/swiggy:latest .
```

### Push Docker Image

```bash
docker push hhvnagasai/swiggy:latest
```

---

# Dockerfile

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

---

## 9. Trivy Image Scan

Scans Docker image for:

* OS Vulnerabilities
* Package Vulnerabilities
* Security Issues

```bash
trivy image hhvnagasai/swiggy:latest
```

---

## 10. Docker Container Deployment

Deploys application container on AWS EC2 instance.

```bash
docker run -d --name swiggy -p 3000:3000 hhvnagasai/swiggy:latest
```

---

# SonarQube Integration

SonarQube was integrated with Jenkins using:

* Sonar Scanner
* Jenkins Webhooks
* Quality Gates

## SonarQube Features Used

* Static Code Analysis
* Security Hotspot Detection
* Maintainability Analysis
* Vulnerability Detection

---

# OWASP Dependency Check

OWASP Dependency Check was implemented to detect:

* Vulnerable Dependencies
* Known CVEs
* High Severity Risks
* Dependency Security Issues

## Real-Time Challenges Faced

* Long NVD database synchronization
* NVD API throttling
* Plugin installation issues
* Resource consumption during scans
* Jenkins scan delays

---

# Trivy Security Scanning

Trivy was used for:

## Filesystem Scanning

```bash
trivy fs .
```

## Docker Image Scanning

```bash
trivy image hhvnagasai/swiggy:latest
```

---

# Jenkins Tools Configured

The following tools were configured in Jenkins:

* JDK 21
* NodeJS
* Sonar Scanner
* OWASP Dependency Check
* Docker
* Trivy

---

# Application Access URLs

## Jenkins

```text
http://<EC2-PUBLIC-IP>:8080
```

---

## SonarQube

```text
http://<EC2-PUBLIC-IP>:9000
```

---

## Application

```text
http://<EC2-PUBLIC-IP>:3000
```

---

# Docker Commands Used

## Check Running Containers

```bash
docker ps
```

---

## View Container Logs

```bash
docker logs swiggy
```

---

## Stop Container

```bash
docker stop swiggy
```

---

## Remove Container

```bash
docker rm swiggy
```

---

# Real-Time Troubleshooting Scenarios

During implementation, several real-world DevOps and DevSecOps issues were encountered and resolved.

## Issues Faced

* Jenkins startup failures
* SonarQube container crashes
* Docker permission issues for Jenkins user
* OWASP plugin installation issues
* NVD database synchronization delays
* Security Group port access issues
* Docker image deployment mismatches
* Git synchronization conflicts
* Container runtime failures
* Resource exhaustion on EC2

---

# Security Best Practices Implemented

* Shift Left Security
* Automated Vulnerability Scanning
* CI/CD Security Integration
* Docker Image Security Scanning
* Dependency Risk Analysis
* Infrastructure as Code
* Automated Container Deployment

---

# Learning Outcomes

This project demonstrates practical experience with:

* Jenkins CI/CD Pipelines
* DevSecOps Workflows
* SonarQube Integration
* OWASP Dependency Check
* Trivy Security Scanning
* Docker Containerization
* Terraform Infrastructure Provisioning
* AWS EC2 Deployment
* GitHub Integration
* Real-Time Troubleshooting

---

# Future Enhancements

Potential improvements include:

* Kubernetes Deployment
* Amazon EKS Integration
* ArgoCD GitOps Deployment
* Helm Charts
* Prometheus Monitoring
* Grafana Dashboards
* Slack Notifications
* Multi-Environment Deployment
* SAST & DAST Integration
* Blue-Green Deployment Strategy

---

# Author - P. HARIHARA VENKATA NAGASAI

Developed as part of enterprise-grade DevOps and DevSecOps training on AWS.
