# AWS Concepts – SQS, SNS & ECS

## 19. Amazon SQS (Simple Queue Service)

### What is SQS?
Amazon SQS is a fully managed message queuing service that allows applications to communicate asynchronously.

### Key Features
- Decouples application components.
- Stores messages until they are processed.
- Supports automatic message retention.
- Improves application reliability.
- Supports Standard and FIFO queues.

### How It Works

```text
Producer → SQS Queue → Consumer
(Spring Boot)          (Worker)
```

### Queue Types
- **Standard Queue:** High throughput, at-least-once delivery, best-effort ordering.
- **FIFO Queue:** Preserves message order and supports deduplication.

### Real-World Example
An e-commerce application places an order. SQS stores the order-processing message, and a background worker processes it.

**Interview:** 
What is SQS?

SQS is an AWS message queuing service used for asynchronous communication between distributed application components.

---

## 20. Amazon SNS (Simple Notification Service)

### What is SNS?
Amazon SNS is a fully managed publish-subscribe messaging service used to send notifications to multiple subscribers.

### Key Features
- Pub/Sub messaging.
- Fan-out message delivery.
- Email and SMS notifications.
- Integration with SQS and Lambda.
- Event-driven architecture.

### How It Works

```text
       Publisher
           |
           v
       SNS Topic
       /   |   \
      v    v    v
    SQS  Lambda Email
```

### Real-World Example
When an order is placed, SNS can publish an event to multiple subscribers for email notifications, inventory updates, and other workflows.

**Interview:** 
What is SNS?

SNS is a publish-subscribe messaging service that distributes messages from publishers to multiple subscribers.

---

## 21. Amazon ECS (Elastic Container Service)

### What is ECS?
Amazon ECS is a fully managed container orchestration service used to deploy, manage, and scale Docker containers.

### Key Components
- **Cluster:** Logical group of ECS resources.
- **Task Definition:** Blueprint describing containers, images, CPU, memory, and configuration.
- **Task:** Running instance of a task definition.
- **Service:** Maintains the desired number of running tasks.
- **Container Instance:** EC2 infrastructure used by ECS when using the EC2 launch type.

### Launch Types
- **EC2:** Run containers on EC2 instances that you manage.
- **Fargate:** Run containers without managing the underlying servers.

### How It Works

```text
       Docker Image
            |
            v
       ECS Cluster
            |
            v
       ECS Service
            |
       -----------
       |         |
       v         v
     Task 1    Task 2
   (Container)(Container)
```

### Real-World Example
Deploy multiple Spring Boot microservices as Docker containers using ECS and Fargate.

**Interview:** 
What is ECS?

ECS is an AWS container orchestration service used to deploy, manage, and scale containerized applications.

---

## Quick Revision

| Service | Main Purpose |
|---|---|
| SQS | Message queuing |
| SNS | Publish-subscribe notifications |
| ECS | Container orchestration |

## Important Differences

| SQS | SNS |
|---|---|
| Message queue | Pub/Sub messaging |
| Consumers poll for messages | Pushes messages to subscribers |
| Supports Standard and FIFO queues | Supports topics and subscriptions |
| Decouples producers and consumers | Distributes messages to multiple subscribers |