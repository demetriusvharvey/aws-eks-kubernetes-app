# AWS EKS Kubernetes App with Terraform

## Project Overview

This project demonstrates how to provision an Amazon EKS cluster with Terraform and deploy a containerized Python Flask application to Kubernetes using Deployments and Services.

The goal of this project was to gain hands-on experience with Kubernetes orchestration, Amazon EKS, Terraform-based infrastructure provisioning, and application deployment troubleshooting.

## Architecture

Traffic flow:

Internet -> AWS Load Balancer -> Kubernetes Service -> Pods -> Flask Application

The deployed application also uses database connection environment variables to connect to an existing PostgreSQL backend.

## Tech Stack

- AWS
- Amazon EKS
- Terraform
- Kubernetes
- kubectl
- Docker
- Python
- Flask

## Project Structure

```text
cloud-engineer-project-2-eks/
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── terraform/
│   ├── provider.tf
│   ├── vpc.tf
│   ├── eks.tf
│   └── outputs.tf
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
└── README.md

What This Project Does
Provisions an Amazon EKS cluster using Terraform
Creates a custom VPC with public subnets
Deploys a containerized Flask application to Kubernetes
Uses a Deployment to manage pod replicas
Uses a Service of type LoadBalancer to expose the application publicly
Demonstrates Kubernetes troubleshooting using pod logs and describe output
Injects required database environment variables into the pod spec
Deployment Steps
1. Provision infrastructure
terraform init
terraform plan
terraform apply
2. Configure kubectl for the EKS cluster
aws eks update-kubeconfig --region us-east-1 --name cloud-engineer-eks
3. Verify nodes
kubectl get nodes
4. Deploy the application
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
5. Verify pods
kubectl get pods
6. Verify service and public endpoint
kubectl get svc
Troubleshooting Performed

During deployment, the application pods initially failed and entered a restart loop. Pod inspection and logs showed that the application required database environment variables that were not yet defined in the Kubernetes Deployment.

This was resolved by adding the required environment variables to the container spec in deployment.yaml and restarting the Deployment.

Skills Demonstrated
Infrastructure as Code with Terraform
Kubernetes cluster provisioning with Amazon EKS
Kubernetes workload deployment using Deployments and Services
Container orchestration concepts
Kubernetes debugging with kubectl describe and kubectl logs
Runtime configuration management with environment variables
Public application exposure with AWS load balancing
Key Learnings
How Amazon EKS provides managed Kubernetes on AWS
The difference between Kubernetes Deployments, Pods, and Services
How kubectl interacts with the Kubernetes API
How Kubernetes Services expose applications
How runtime configuration affects container startup
How to troubleshoot crashing pods using Kubernetes logs and events