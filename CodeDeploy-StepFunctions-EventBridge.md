# AWS Concepts – CodeDeploy, Step Functions & EventBridge

## 34. AWS CodeDeploy

### What is CodeDeploy?
AWS CodeDeploy is a deployment automation service used to deploy applications to EC2, Lambda, and on-premises servers.

### Key Features
- Automated application deployment.
- Rolling deployments.
- Blue/Green deployments.
- Deployment monitoring and rollback.
- Integration with CodePipeline.

### Deployment Types

- **In-Place Deployment:** Updates the application on existing instances.
- **Blue/Green Deployment:** Deploys a new environment and shifts traffic to it.

### How It Works

```text
       Application Code
              |
              v
         CodeDeploy
              |
       --------------
       |            |
       v            v
     EC2          Lambda
       |
       v
  New Application
```

### Real-World Example
You have a Spring Boot application running on EC2.

Whenever a new version is released, CodeDeploy automatically deploys the updated JAR file to EC2 and can restart the application.

### Interview Questions

**Q1. What is AWS CodeDeploy?**

CodeDeploy automates application deployments to EC2, Lambda, and on-premises servers.

**Q2. What is Blue/Green Deployment?**

It creates a new environment alongside the existing one and shifts traffic to the new environment after validation.

**Q3. What is In-Place Deployment?**

It updates the application on existing instances instead of creating a separate environment.

---

## 35. AWS Step Functions

### What is Step Functions?
AWS Step Functions is a serverless workflow orchestration service used to coordinate multiple AWS services and application tasks.

It helps build workflows using state machines.

### Key Features
- Workflow automation.
- Visual workflow design.
- Error handling and retries.
- Integration with Lambda and other AWS services.
- Supports sequential and parallel execution.

### Important Concepts

- **State Machine:** Defines the workflow.
- **Task State:** Executes a task.
- **Choice State:** Makes decisions.
- **Parallel State:** Runs multiple branches simultaneously.
- **Wait State:** Pauses execution.

### How It Works

```text
       Start Workflow
             |
             v
       Validate Order
             |
             v
       Process Payment
             |
             v
      Update Inventory
             |
             v
        Send Email
             |
             v
            End
```

### Real-World Example
In an e-commerce application:

1. Customer places an order.
2. Step Functions validates the order.
3. Payment is processed.
4. Inventory is updated.
5. Confirmation email is sent.

If payment fails, the workflow can follow a failure-handling path.

### Interview Questions

**Q1. What is AWS Step Functions?**

It is a serverless workflow orchestration service used to coordinate tasks and AWS services.

**Q2. What is a State Machine?**

A state machine defines the sequence and logic of a workflow.

**Q3. Step Functions vs Lambda?**

Lambda executes individual functions, whereas Step Functions coordinates multiple tasks into workflows.

---

## 36. AWS EventBridge

### What is EventBridge?
Amazon EventBridge is a serverless event bus service used to receive, filter, route, and deliver events between applications and AWS services.

### Key Features
- Event-driven architecture.
- Event filtering and routing.
- Scheduled events.
- Integration with Lambda, SQS, and Step Functions.
- Custom and AWS service events.

### How It Works

```text
     AWS Services / Application
                |
                v
           EventBridge
                |
          Event Rules
                |
        ----------------
        |       |      |
        v       v      v
      Lambda   SQS   Step Functions
```

### Real-World Example
In an e-commerce application:

When an order is successfully created, the application publishes an event.

EventBridge routes that event to:
- Lambda for sending notifications.
- SQS for inventory processing.
- Step Functions for order fulfillment.

### Interview Questions

**Q1. What is Amazon EventBridge?**

EventBridge is a serverless event bus service used to route events between applications and AWS services.

**Q2. What is an Event Bus?**

An event bus receives events from different sources and routes them to configured targets using rules.

**Q3. EventBridge vs SNS?**

EventBridge supports event filtering, rules, and routing across multiple targets. SNS primarily provides publish-subscribe messaging and fan-out delivery.

---

## Quick Revision

| Service | Main Purpose |
|---|---|
| CodeDeploy | Automated application deployment |
| Step Functions | Workflow orchestration |
| EventBridge | Event routing and automation |

## Real-World Project Connection

For a Spring Boot e-commerce microservices application:

1. **CodeDeploy:** Deploy updated application versions.
2. **Step Functions:** Coordinate order processing workflows.
3. **EventBridge:** Route order and payment events to different services.

---

## AWS Learning Roadmap – Completed

- [x] 1–12: AWS Fundamentals, EC2, AMI, EBS, VPC, S3, IAM, CloudWatch, ELB
- [x] 13–15: Auto Scaling, RDS, DynamoDB
- [x] 16–18: Route 53, CloudFront, Lambda
- [x] 19–21: SQS, SNS, ECS
- [x] 22–24: EKS, Fargate, ECR
- [x] 25–27: ECR, CloudFormation, Systems Manager
- [x] 28–30: Secrets Manager, KMS, CloudTrail
- [x] 31–33: WAF, CodePipeline, CodeBuild
- [x] 34–36: CodeDeploy, Step Functions, EventBridge

**Total: 36 topics completed!**