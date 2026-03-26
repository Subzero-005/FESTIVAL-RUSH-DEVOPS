# Festival Rush

**Festival Rush** is a modern, full-stack web application designed for a scalable online shopping platform. Beyond just the application code, the project is heavily focused on **DevOps and cloud infrastructure**, featuring a complete, production-ready CI/CD and orchestration setup.

## Project Structure
- **`/client`**: Frontend built with React 19, React Router, and Vite. Containerized using Nginx to serve static files.
- **`/server`**: Backend built with Node.js and Express. Uses JWT for auth, bcryptjs for hashing, and connects to PostgreSQL.
- **`/terraform`**: Infrastructure as Code (IaC) to provision AWS VPC, EKS (Kubernetes), ECR (Registry), and RDS (Database).
- **`/k8s`**: Kubernetes manifests including Deployments, Services, Horizontal Pod Autoscalers, and an AWS ALB Ingress Controller.
- **`/ansible`**: Configuration management playbooks to configure Jenkins worker nodes with Docker and K8s tools.
- **`Jenkinsfile`**: A complete CI/CD pipeline that tests, builds Docker images, pushes to ECR, deploys to EKS, and runs smoke tests.

## DevOps Architecture Deep Dive

The DevOps setup for this project represents an end-to-end, automated deployment strategy using modern Cloud-Native infrastructure via AWS.

### 1. Automation & CI/CD: Jenkins
The heart of the continuous integration and delivery pipeline is the `Jenkinsfile`. Every time code is pushed, Jenkins automatically triggers a multi-stage pipeline:
- **Build & Test**: Installs NPM dependencies separately for the client and server. Runs API health checks and end-to-end Selenium UI tests.
- **Dockerization**: Packages the applications into lightweight, standalone container images.
- **Registry Push**: Logs into the **AWS ECR (Elastic Container Registry)** and pushes the newly built images with the current build tag.
- **Kubernetes Deployment**: Authenticates with the AWS EKS cluster and automatically updates the Kubernetes Deployments to use the newly pushed images.
- **Smoke Testing**: Validates the public Load Balancer URL to verify it returns a HTTP 200 OK status.

### 2. Infrastructure as Code (IaC): Terraform
The infrastructure is defined strictly as code.
- **`vpc.tf`**: Sets up the foundational networking (private and public subnets).
- **`eks.tf`**: Provisions the **Elastic Kubernetes Service** (EKS) cluster.
- **`ecr.tf` & `rds.tf`**: Provisions the Container Registry and the managed PostgreSQL database.

### 3. Container Orchestration: Kubernetes
Kubernetes handles how the application runs inside the cluster:
- **Deployments & Services (`client.yaml`, `server.yaml`)**: Define replicas and inter-service networking.
- **Horizontal Pod Autoscaling (`hpa.yaml`)**: Monitors CPU/Memory. Dynamically spins up more containers during traffic spikes ("Rush") and scales down otherwise.
- **Ingress (`ingress.yaml`)**: Integrates with the **AWS Application Load Balancer**. API requests route to the Node.js backend (`server-service:3001`), while web traffic routes to the React frontend (`client-service:80`).

### 4. Configuration Management: Ansible
Used for configuring bare-metal servers or EC2 instances—specifically CI/CD runners.
- Installs the Docker daemon to build images.
- Installs Kubernetes tools (`kubectl`) so Jenkins can communicate with the EKS cluster.
