# AWS Concepts – EKS, Fargate & ECR

## 22. Amazon EKS (Elastic Kubernetes Service)

### What is EKS?
Amazon EKS is a managed Kubernetes service used to deploy, manage, and scale containerized applications on AWS.

### Key Features
- Managed Kubernetes control plane.
- Supports Docker containers.
- Automatic scaling integrations.
- Integrates with IAM and VPC.
- Supports EC2 and Fargate compute.

### Architecture

```text
       Developer
           |
           v
        Amazon EKS
           |
      Kubernetes
        Cluster
           |
      -----------
      |         |
      v         v
    Pod 1     Pod 2
 (Spring)   (React)
```

**Interview:** What is EKS?

EKS is AWS's managed Kubernetes service for running containerized applications.

---

## 23. AWS Fargate

### What is Fargate?
AWS Fargate is a serverless compute engine for running containers without managing EC2 instances.

### Key Features
- No server management.
- Automatic infrastructure scaling.
- Pay for allocated resources.
- Integrates with ECS and EKS.
- Supports containerized applications.

### Architecture

```text
     Docker Image
          |
          v
       ECS / EKS
          |
          v
       Fargate
          |
          v
   Running Container
```

**Interview:** What is Fargate?

Fargate is a serverless compute engine that runs containers without requiring users to manage servers.

---

## 24. Amazon ECR (Elastic Container Registry)

### What is ECR?
Amazon ECR is a fully managed container image registry used to store, manage, and retrieve Docker and OCI container images.

### Key Features
- Private and public repositories.
- Image versioning through tags.
- Image scanning.
- IAM-based access control.
- Integration with ECS and EKS.

### Architecture

```text
 Developer
     |
     v
 Docker Build
     |
     v
 Amazon ECR
 (Image Storage)
     |
     v
   ECS / EKS
     |
     v
 Running Containers
```

**Interview:** What is ECR?

ECR is an AWS container registry used to securely store and manage container images.

---

## Quick Revision

| Service | Main Purpose |
|---|---|
| EKS | Managed Kubernetes |
| Fargate | Serverless container compute |
| ECR | Container image registry |

## Important Differences

| EKS | ECS |
|---|---|
| Kubernetes-based | AWS-native orchestration |
| Supports Kubernetes tools | Uses ECS APIs and task definitions |
| Suitable for Kubernetes workloads | Suitable for AWS-integrated container workloads |

| ECR | ECS |
|---|---|
| Stores container images | Runs and manages containers |
| Image registry | Container orchestration |