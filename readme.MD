# Roboshop 3 Tier Architecture

Project Deployment Documentation

This repository is part of a multi-phase project that demonstrates various deployment methods. Each deployment method is documented in separate repositories, allowing you to explore the implementation of each approach. Below is an overview of the different layers and deployment strategies used in this project.

Deployment Methods Overview
1. Manual Deployment on EC2

This phase involves manually setting up an EC2 instance and deploying the project directly on it. This approach allows for full control and understanding of the deployment environment.

For more details on this approach, refer to the manual deployment repository
.

2. Shell Script Deployment on EC2

In this phase, the deployment process is automated using shell scripts. This helps streamline repetitive tasks and allows for easier configuration of EC2 instances.

What is Included:

Shell scripts to automate the environment setup and project deployment.

Step-by-step instructions for running the scripts on EC2 instances.

Repository: [Shell Scripts Deployment](https://github.com/Zakeer3551/roboshop-shell-script.git)

3. Ansible Deployment on EC2

This phase introduces Ansible for automation. Ansible is used to configure the EC2 instances and deploy the project in a more structured, repeatable manner.

What is Included:

Ansible playbooks for provisioning and deploying the project.

A more declarative approach to configuration management.

Repository: Ansible Deployment

4. Terraform Deployment on EC2

The use of Terraform allows for infrastructure provisioning as code. This phase involves provisioning EC2 instances and configuring them for the application.

What is Included:

Terraform configuration files for provisioning EC2 instances.

Automated environment setup and deployment process.

Repository: Terraform Deployment

5. Dockerfile Deployment on EC2

Here, the project is containerized using Docker. The application is packaged into a Docker container and deployed on EC2 instances.

What is Included:

A Dockerfile for building the project’s container image.

Steps for running the Docker container on EC2.

Repository: Docker Deployment

6. Kubernetes Deployment on EC2

This phase sets up Kubernetes on EC2 instances to manage the deployment of the application in containers. Kubernetes provides scalability and better resource management.

What is Included:

Kubernetes configuration files for setting up the cluster and deploying the project.

Instructions for deploying the application on a Kubernetes cluster.

Repository: Kubernetes Deployment

7. Provisioning and Deploying on EKS with Terraform

This final phase involves provisioning an EKS cluster using Terraform and deploying the project on AWS's managed Kubernetes service (EKS).

What is Included:

Terraform scripts for provisioning the EKS cluster.

Steps for deploying the application to EKS.

Repository: EKS Deployment

Conclusion

This documentation provides an overview of the different deployment methods used in this project. Each method is detailed in its own repository, allowing you to explore the unique aspects of each deployment approach. Follow the provided repository links to dive deeper into each method.

![alt text](roboshop.jpg)