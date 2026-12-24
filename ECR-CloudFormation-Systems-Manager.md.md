
# AWS Concepts – ECR, CloudFormation & Systems Manager

## 25. Amazon ECR (Elastic Container Registry)

### What is ECR?
Amazon ECR is a fully managed container image registry used to store, manage, and retrieve Docker and OCI images.

### Key Features
- Store Docker images securely.
- Private and public repositories.
- Image scanning for vulnerabilities.
- IAM-based access control.
- Integration with ECS and EKS.

### How It Works

```text
Developer
    |
    v
Docker Build
    |
    v
Amazon ECR
(Store Image)
    |
    v
ECS / EKS
    |
    v
Running Container
```

### Real-World Example
You develop a Spring Boot application and create a Docker image.

1. Build the Docker image.
2. Push the image to Amazon ECR.
3. Configure ECS to pull the image from ECR.
4. ECS runs your application in containers.

### Interview Questions

**Q1. What is Amazon ECR?**

Amazon ECR is a managed AWS container registry used to store and manage Docker images.

**Q2. What is the difference between ECR and ECS?**

ECR stores container images, whereas ECS deploys and manages containers.

**Q3. How does ECS access private ECR images?**

ECS uses appropriate IAM permissions to authenticate and retrieve images from private ECR repositories.

---

## 26. AWS CloudFormation

### What is CloudFormation?
AWS CloudFormation is an Infrastructure as Code (IaC) service used to create and manage AWS resources through templates.

Instead of creating resources manually, you define them in a template.

### Key Features
- Infrastructure as Code.
- Automated resource provisioning.
- Repeatable infrastructure deployment.
- YAML and JSON templates.
- Stack management and rollback support.

### How It Works

```text
CloudFormation Template
       |
       v
CloudFormation Stack
       |
   -----------
   |    |    |
   v    v    v
  EC2  S3   RDS
```

### Real-World Example
Suppose your project needs:
- 2 EC2 instances
- 1 S3 bucket
- 1 security group

You define these resources in a CloudFormation YAML template. CloudFormation creates and manages them as a stack.

### Simple YAML Example

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Resources:
  MyBucket:
    Type: AWS::S3::Bucket
```

### Interview Questions

**Q1. What is AWS CloudFormation?**

CloudFormation is an Infrastructure as Code service that provisions and manages AWS resources using templates.

**Q2. What is a CloudFormation Stack?**

A stack is a collection of AWS resources managed together through a CloudFormation template.

**Q3. Which languages are supported for CloudFormation templates?**

YAML and JSON.

**Q4. What is the benefit of Infrastructure as Code?**

It makes infrastructure deployment repeatable, consistent, automated, and easier to maintain.

---

## 27. AWS Systems Manager (SSM)

### What is AWS Systems Manager?
AWS Systems Manager is a service used to centrally manage, monitor, and automate operational tasks across AWS resources and hybrid environments.

### Key Features
- Session Manager: Secure server access without SSH keys or open inbound ports.
- Run Command: Execute commands remotely.
- Patch Manager: Manage operating system patches.
- Parameter Store: Store configuration values and secrets.
- Automation: Automate operational tasks.

### How It Works

```text
       AWS Systems Manager
                |
       --------------------
       |        |         |
       v        v         v
    Session   Run      Patch
    Manager   Command  Manager
       |        |         |
       v        v         v
      EC2      EC2       EC2
```

### Real-World Example
Suppose you manage 50 EC2 instances running Linux.

Instead of connecting to every server individually, you can use Systems Manager Run Command to execute a command across multiple managed instances.

For example:

```bash
sudo systemctl restart nginx
```

You can also use Session Manager to access an instance without opening SSH port 22.

### Interview Questions

**Q1. What is AWS Systems Manager?**

It is an AWS service for centrally managing and automating operational tasks across cloud and hybrid infrastructure.

**Q2. What is Session Manager?**

Session Manager provides secure access to managed instances without requiring SSH keys or open inbound ports.

**Q3. What is Run Command?**

Run Command allows administrators to execute commands remotely on managed instances.

**Q4. What is Patch Manager?**

Patch Manager helps automate operating system patching across managed instances.

---

## Quick Revision

| Service | Main Purpose |
|---|---|
| Amazon ECR | Store container images |
| CloudFormation | Infrastructure as Code |
| Systems Manager | Manage and automate infrastructure |

## Real-World Project Connection

Imagine deploying a Spring Boot microservices application:

1. Build Docker images and store them in ECR.
2. Use CloudFormation to create EC2, networking, and other AWS resources.
3. Use Systems Manager to remotely manage instances and automate maintenance.

## Completed Topics: 27 / 36

## Next Topics

1. AWS Secrets Manager
2. AWS KMS
3. AWS CloudTrail
