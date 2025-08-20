**Jenkins-Project **🚀

This project demonstrates a CI/CD pipeline for a simple Python Flask web application using Jenkins, Docker, and Kubernetes.

**Project Overview**
	•	A Python Flask web app (app.py) with a basic API endpoint.
	•	Unit test file (test_app.py) to validate the app.
	•	Dependencies managed via requirements.txt.
	•	Dockerfile to containerize the application.
	•	Jenkinsfile to automate CI/CD pipeline stages:
	1.	Checkout code from GitHub
	2.	Install dependencies & run tests
	3.	Build Docker image
	4.	(Optional) Push Docker image to a registry
	5.	Deploy to Kubernetes
	•	Kubernetes deployment YAML (k8s-deployment.yaml) to run the app in a cluster.

**Technologies Used**
	•	Python (Flask) – Web framework
	•	Pytest – Testing framework
	•	Docker – Containerization
	•	Jenkins – CI/CD automation
	•	Kubernetes – Orchestration

**How the Pipeline Works**
	1.	Developer pushes code to GitHub
	2.	Jenkins automatically:
	•	Pulls the repository
	•	Installs dependencies
	•	Runs unit tests
	•	Builds Docker image
	•	(Optional) Pushes Docker image to DockerHub
	•	Deploys the app to Kubernetes

**Future Enhancements**
	•	Add GitHub Webhook for auto-triggered Jenkins builds
	•	Push Docker image to DockerHub or GCP Artifact Registry
	•	Deploy on a managed Kubernetes service (GKE/AKS/EKS)

**How to Use This Repository**
	Clone this repo:
git clone https://github.com/<your-username>/jenkins-project.git
cd jenkins-project
