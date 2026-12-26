🚀 Waso DevOps Project

Jenkins Master-Slave Architecture with Docker & GitHub Webhooks
Project Status: 🚧 Work in Progress

📌 Project Overview
This project focuses on building a practical DevOps environment using AWS EC2, Jenkins, Docker, and GitHub.

The main objective is to configure Jenkins Master-Slave architecture, integrate GitHub Webhooks for automatic build triggering, and deploy a website inside Docker containers on multiple Jenkins nodes.

Kubernetes, Prometheus, and Grafana will be integrated in upcoming phases.

🛠️ Technologies Used

Technology	Purpose
AWS EC2	Cloud infrastructure
Ubuntu 24.04 LTS	Operating system
Jenkins	Build automation and job management
Git & GitHub	Source code management
GitHub Webhooks	Automatic build triggering
Docker	Containerization
Apache2	Web server
Docker Volumes	Workspace mounting


⚙️ Implementation Details


https://github.com/user-attachments/assets/2599a1e4-3731-491a-b677-fdcb05a1555d



https://github.com/user-attachments/assets/29ef3298-0c6e-4d74-a36c-c3d06cdc1149


1. Dev Server Setup
Installed required packages.
Downloaded the Waso Strategy website template.
Created a Dockerfile.
Initialized a Git repository.
Pushed website source code to GitHub.
2. Jenkins Master Setup
Installed Java 21.
Installed and configured Jenkins.
Installed Git and Docker.
Started and enabled Jenkins services.
3. Jenkins Slave Configuration
Created a separate Ubuntu EC2 instance.
Installed Java 21, Git, and Docker.
Configured the Jenkins Slave node.
Connected the Slave with Jenkins Master using SSH.
4. Docker Configuration
Created a Dockerfile to build an Apache-based website image.

Dockerfile:

FROM ubuntu

RUN apt-get update -y

RUN apt-get install -y apache2

COPY . /var/www/html

CMD ["/usr/sbin/apache2ctl", "-D", "FOREGROUND"]
5. GitHub Webhook Integration
Integrated the GitHub repository with Jenkins.
Configured the GitHub Webhook URL.
Enabled GitHub hook trigger for GITScm polling.
Configured Jenkins jobs to respond to GitHub push events.
6. Jenkins Job Configuration
Created and configured:

Freestyle Project
Multi-configuration Project
Build execution on Built-in node and Slave node.
7. Docker Volume Integration
Used Docker bind mounting to connect the Jenkins workspace with the Apache web directory.

sudo docker run -itd \
--name container1 \
--restart unless-stopped \
-p 5000:80 \
-v "$WORKSPACE":/var/www/html \
webserver-image
This allows the container to serve website files directly from the Jenkins workspace.

🎯 Upcoming Implementation
The following technologies will be integrated in future phases:

Kubernetes: Container orchestration and application deployment.
Prometheus: Infrastructure and application monitoring.
Grafana: Monitoring dashboards and visualization.
📚 Key Learning Outcomes
AWS EC2 instance management.
Jenkins Master-Slave architecture.
GitHub repository integration.
GitHub Webhook configuration.
Jenkins Freestyle and Multi-configuration jobs.
Docker image and container management.
Docker bind mounts.
Distributed build execution.
💻 GitHub Repository
Waso-Devops – GitHub

📌 Project Status
Currently in Progress

This project is being developed step by step as part of my hands-on learning journey in AWS Cloud and DevOps.

More tools, configurations, and implementation details will be added as the project progresses.

Developed by: Aniket Nerkar

Focus Areas: AWS Cloud | Linux | Docker | Jenkins | Kubernetes | Monitoring
