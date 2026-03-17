# 🛒 DevOps Infrastructure: Store & AI Chatbot

### 🚀 End-to-End Automated Cloud-Native Deployment

This project demonstrates a fully automated microservices architecture using Infrastructure as Code (IaC), containerization, Kubernetes orchestration, and CI/CD pipelines.

It features:

* 🛍️ Flask-based E-commerce Store
* 🤖 AI-powered LLM Chatbot (Llama 3.1 via NVIDIA NIM)

---

## 🏗️ Architecture Overview

* Developer pushes code to GitHub
* GitHub Actions builds Docker images
* Images pushed to Docker Hub
* Deployment triggered via SSH on AWS EC2
* K3s manages containers (pods)
* Store exposed via NodePort

---

## 🛠 Tech Stack & Tools

* Cloud Provider: AWS (EC2, VPC, Security Groups)
* Infrastructure as Code: Terraform
* Containerization: Docker
* Orchestration: K3s (Lightweight Kubernetes)
* CI/CD: GitHub Actions
* Backend: Python (Flask)
* AI/ML: Llama 3.1 (NVIDIA NIM API)

---

## 📂 Project Structure

```bash
DevOps-Project-Solo/
│── .github/workflows/
│   └── deploy.yaml
│
│── app/
│   ├── chatbot/
│   │   ├── Dockerfile
│   │   ├── app.py
│   │   └── requirements.txt
│   │
│   ├── store/
│   │   ├── Dockerfile
│   │   ├── app.py
│   │   └── requirements.txt
│
│── terraform/
│   └── main.tf
│
│── docker-compose.yaml
│── deployment.yaml
│── .gitignore
│── README.md
```

---

## 📋 Prerequisites

* Git
* Terraform (v1.5+)
* AWS CLI (`aws configure`)
* Docker & Docker Hub account
* GitHub account

---

## 🚀 Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/HarshShahdeo1/DevOps-Project-Solo.git
cd DevOps-Project-Solo
```

---

### 2️⃣ Provision Infrastructure (Terraform)

```bash
cd terraform
terraform init
terraform plan
terraform apply --auto-approve
```

This will:

* Create AWS EC2 instance
* Output SERVER_IP
* Generate SSH key

---

### 3️⃣ Configure GitHub Secrets

Go to: Repo → Settings → Secrets → Actions

Add:

* SERVER_IP
* SSH_PRIVATE_KEY
* DOCKER_USERNAME
* DOCKER_PASSWORD
* NVIDIA_API_KEY

---

### 4️⃣ Trigger CI/CD Pipeline

```bash
git add .
git commit -m "Deploy project"
git push origin main
```

---

## 🖥️ Access the Application

After deployment:

* Store: http://<YOUR_SERVER_IP>:30000
* Chatbot: Available inside the store UI

---

## ⚙️ Local Development

```bash
docker-compose up --build
```

---

## 🔄 CI/CD Workflow

* Push code to GitHub
* GitHub Actions runs
* Docker images built
* Images pushed to Docker Hub
* Deployment via SSH
* Kubernetes applies deployment.yaml

---

## 🛡 Security Note

This is a demo project:

* Uses SSH authentication
* NodePort exposure

Production improvements:

* Ingress (NGINX)
* HTTPS (Cert-Manager)
* Monitoring & scaling

---

## 🎯 Key Highlights

* End-to-end DevOps pipeline
* Microservices architecture
* Terraform + CI/CD automation
* Kubernetes deployment
* AI chatbot integration

---

## 👨‍💻 Author

Harsh Shahdeo
https://github.com/HarshShahdeo1

---

## ⭐ Support

* Star ⭐ the repo
* Fork 🍴 it
* Contribute 🤝

---

## 🚀 Future Improvements

* Add monitoring (Prometheus + Grafana)
* Use AWS EKS
* Add Load Balancer
* Improve chatbot
