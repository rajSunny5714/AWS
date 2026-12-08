# Amazon Elastic Load Balancing (ELB)

## 1. What is Elastic Load Balancing?

**Elastic Load Balancing (ELB)** is an AWS service that automatically distributes incoming application traffic across multiple targets, such as EC2 instances, containers, and IP addresses.

It improves:
- High availability
- Application performance
- Fault tolerance
- Scalability
- Reliability

**Example:** Suppose your Spring Boot application runs on three EC2 instances. Instead of sending all requests to one server, ELB distributes incoming requests across all three instances.

## 2. Why Do We Need Load Balancing?

Without a load balancer:

- One EC2 instance may receive all traffic.
- The server can become overloaded.
- If the instance fails, the application may become unavailable.
- Managing traffic manually becomes difficult.

With ELB:

- Traffic is distributed across healthy targets.
- Unhealthy instances can be avoided automatically.
- Applications can handle more concurrent users.
- High availability becomes easier to achieve.

## 3. How ELB Works

```text
                 Users
                   |
                   v
          Elastic Load Balancer
                   |
          ---------------------
          |         |         |
          v         v         v
       EC2-1      EC2-2     EC2-3
       Healthy    Healthy   Healthy
          |         |         |
          v         v         v
        Spring Boot Applications
```

**Working process:**

1. Users send HTTP or HTTPS requests.
2. ELB receives incoming traffic.
3. It checks the health of registered targets.
4. It forwards requests to healthy targets according to its routing algorithm.
5. If a target becomes unhealthy, ELB stops routing new requests to it until it becomes healthy again.

## 4. Types of Elastic Load Balancers

AWS provides four main types of load balancers.

### A. Application Load Balancer (ALB)

ALB works at **Layer 7 (Application Layer)**.

It supports HTTP and HTTPS traffic and can route requests based on:
- URL path
- Hostname
- HTTP headers
- Query strings
- HTTP methods

**Example:**

```text
                 User Request
                       |
                       v
              Application Load Balancer
                       |
              ---------------------
              |                   |
              v                   v
       /api/users             /api/orders
              |                   |
              v                   v
        User Service         Order Service
```

Use cases:
- Spring Boot REST APIs
- Microservices architecture
- Web applications
- Container-based applications

### B. Network Load Balancer (NLB)

NLB works at **Layer 4 (Transport Layer)**.

It handles TCP, UDP, and TLS traffic and is designed for very high performance and low latency.

Use cases:
- High-throughput applications
- Real-time applications
- TCP/UDP workloads
- Applications requiring static IP addresses

### C. Gateway Load Balancer (GWLB)

GWLB works at **Layer 3 (Network Layer)** and helps deploy, scale, and manage virtual network appliances.

Use cases:
- Firewalls
- Intrusion detection systems
- Deep packet inspection
- Network security appliances

### D. Classic Load Balancer (CLB)

CLB is the older generation of AWS load balancer.

It supports basic Layer 4 and Layer 7 load balancing.

For new applications, AWS generally recommends choosing ALB or NLB based on the workload requirements.

## 5. ALB vs NLB vs GWLB vs CLB

| Feature | ALB | NLB | GWLB | CLB |
|---|---|---|---|---|
| OSI Layer | Layer 7 | Layer 4 | Layer 3 | Layer 4/7 |
| Traffic | HTTP/HTTPS | TCP/UDP/TLS | IP traffic | HTTP/HTTPS/TCP/SSL |
| Routing | Content-based | Connection-based | Appliance-based | Basic |
| Best for | Web apps | High performance | Network security | Legacy apps |

## 6. Important ELB Components

### 1. Listeners
A listener checks for connection requests using a configured protocol and port.

Examples:
- HTTP: Port 80
- HTTPS: Port 443

### 2. Target Groups
A target group contains registered targets where the load balancer forwards requests.

Targets can include:
- EC2 instances
- IP addresses
- Lambda functions (for supported ALB configurations)

### 3. Health Checks
Health checks determine whether registered targets are healthy.

For example:

```text
ALB Health Check
       |
       v
GET /actuator/health
       |
   ----------
   |        |
Healthy  Unhealthy
   |        |
Receive   No new
Traffic   Traffic
```

A Spring Boot application can expose a health endpoint using Spring Boot Actuator.

### 4. Availability Zones
An ELB can distribute traffic across enabled Availability Zones to improve availability.

## 7. ELB with Spring Boot Application

Suppose you deploy your Spring Boot application on three EC2 instances.

```text
                  Internet
                     |
                     v
              Application Load
                  Balancer
                     |
          -----------------------
          |          |          |
          v          v          v
        EC2-1      EC2-2      EC2-3
        Port       Port       Port
        8080       8080       8080
          |          |          |
          v          v          v
       Spring     Spring     Spring
       Boot       Boot       Boot
       App        App        App
```

Example:

- EC2-1: `10.0.1.10:8080`
- EC2-2: `10.0.2.10:8080`
- EC2-3: `10.0.3.10:8080`

The ALB forwards incoming requests to healthy instances through a target group.

**Spring Boot health endpoint:**

```properties
management.endpoints.web.exposure.include=health
management.endpoint.health.show-details=never
```

Health endpoint:

```text
GET /actuator/health
```

Example response:

```json
{
  "status": "UP"
}
```

Make sure the ALB health check path, security group rules, and application port are configured correctly.

## 8. ELB vs Auto Scaling

These two AWS services work together but have different responsibilities.

| ELB | Auto Scaling |
|---|---|
| Distributes incoming traffic | Adjusts the number of instances |
| Checks target health | Maintains desired capacity |
| Improves traffic distribution | Helps handle changing demand |
| Routes requests to targets | Launches or terminates instances |

**Example:**

During normal traffic, Auto Scaling maintains two EC2 instances. During high traffic, it can increase the number to five. ELB distributes incoming requests across the healthy registered instances.

## 9. ELB Best Practices

- Deploy targets across multiple Availability Zones.
- Configure appropriate health checks.
- Use HTTPS listeners for secure communication.
- Use ALB for HTTP/HTTPS-based microservices routing.
- Use NLB for high-performance Layer 4 workloads.
- Monitor load balancer metrics using CloudWatch.
- Configure security groups correctly for ALB and its targets.
- Avoid depending on a single EC2 instance.

## 10. Real-World Example

Imagine an e-commerce application built using Spring Boot microservices.

It has:
- User Service
- Product Service
- Order Service
- Payment Service

An Application Load Balancer can route requests based on URL paths:

| Request Path | Target |
|---|---|
| `/users/*` | User Service |
| `/products/*` | Product Service |
| `/orders/*` | Order Service |
| `/payments/*` | Payment Service |

This helps manage incoming traffic without exposing every service directly to users.

## 11. Interview Questions

**Q1. What is Elastic Load Balancing?**

ELB is an AWS service that distributes incoming traffic across multiple registered targets to improve availability and scalability.

**Q2. What is the difference between ALB and NLB?**

ALB works at Layer 7 and supports content-based routing for HTTP/HTTPS traffic. NLB works at Layer 4 and handles TCP, UDP, and TLS traffic with high performance.

**Q3. What is a target group?**

A target group is a collection of registered targets, such as EC2 instances, to which a load balancer forwards requests.

**Q4. What is a health check?**

A health check verifies whether a registered target is functioning correctly. Unhealthy targets are not selected for new traffic.

**Q5. Can ELB distribute traffic across multiple Availability Zones?**

Yes. A load balancer can distribute traffic across enabled Availability Zones.

**Q6. What happens when an EC2 instance becomes unhealthy?**

The load balancer stops routing new requests to that unhealthy target until it passes health checks again.

**Q7. What is the difference between ELB and Auto Scaling?**

ELB distributes traffic among targets, while Auto Scaling automatically adjusts the number of EC2 instances according to configured conditions.

**Q8. Which load balancer is suitable for Spring Boot REST APIs?**

Application Load Balancer (ALB) is generally suitable because it supports HTTP/HTTPS and path-based routing.

## 12. Quick Revision

- ELB = Distributes incoming traffic.
- ALB = Layer 7, HTTP/HTTPS, content-based routing.
- NLB = Layer 4, TCP/UDP/TLS, high performance.
- GWLB = Layer 3, network appliance traffic.
- CLB = Older generation load balancer.
- Listener = Accepts connection requests.
- Target Group = Contains registered targets.
- Health Check = Monitors target health.
- Auto Scaling = Adjusts the number of instances.