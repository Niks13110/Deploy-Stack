# Deploy Stack

**Deploy Stack** is a cloud-native deployment platform inspired by Vercel, built to understand and replicate real-world CI/CD and static hosting workflows. It enables users to deploy frontend applications directly from Git repositories, build them in isolated Docker containers, and serve optimized static assets through dynamic routing with real-time build logs.

---

## Overview

Deploy Stack simulates the core deployment pipeline of modern hosting platforms. It focuses on containerized builds, cloud orchestration, and scalable asset delivery while maintaining clear separation between build, storage, and serving layers.

---

## Key Features

* Git-based project deployments from remote repositories
* Containerized build execution using Docker
* Cloud-native infrastructure leveraging AWS ECS, ECR, and S3
* Dynamic subdomain-based routing per deployment
* Real-time build and deployment logs via WebSockets
* Static asset storage and delivery from Amazon S3

---

## System Architecture

1. User submits a Git repository URL through the application interface
2. Backend service clones the repository
3. A Docker image is built and pushed to AWS ECR
4. Build execution runs as an isolated task on AWS ECS
5. Generated static build artifacts are uploaded to Amazon S3
6. A reverse proxy routes incoming traffic to the appropriate deployment using subdomains
7. Build and deployment logs are streamed to the client in real time using WebSockets

---

## Technology Stack

### Frontend

* React.js
* HTML, CSS, JavaScript

### Backend

* Node.js
* Express.js
* WebSockets

### Cloud and DevOps

* Docker
* AWS ECS (Container Orchestration)
* AWS ECR (Container Registry)
* AWS S3 (Static Asset Storage)
* Reverse Proxy Architecture

### Databases

* MongoDB
* MySQL

### Development Tools

* Git and GitHub
* Visual Studio Code
* Linux (basic shell usage)

---

## Local Setup

### Prerequisites

* Node.js
* Docker
* AWS account with ECS, ECR, and S3 configured

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/deploy-stack.git
cd deploy-stack

# Install dependencies
npm install

# Start the backend server
npm run dev
```

AWS credentials and environment variables must be configured to allow access to ECS, ECR, and S3.

---

## Learning Outcomes

* Practical understanding of CI/CD pipeline design
* Hands-on experience with containerized build environments
* Implementation of reverse proxy routing and subdomain management
* Exposure to cloud-native deployment workflows similar to production hosting platforms

---

## Future Enhancements

* User authentication and access control
* Custom domain support
* Deployment rollback functionality
* Build caching for faster redeployments
* Monitoring and deployment analytics

---

## License

This project is licensed under the MIT License.
