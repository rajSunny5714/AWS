# AWS Concepts – Route 53, CloudFront & Lambda

## 16. Amazon Route 53

### What is Route 53?
Amazon Route 53 is a highly available and scalable **DNS (Domain Name System) web service** that connects domain names to application endpoints.

**Example:** Converts `www.example.com` into an IP address or routes traffic to an AWS resource.

### Key Features
- Domain registration
- DNS routing
- Health checks
- Traffic management
- High availability

### Routing Policies
- Simple Routing
- Weighted Routing
- Latency-Based Routing
- Failover Routing
- Geolocation Routing

### Example

```text
User → www.example.com
          |
          v
      Route 53
          |
          v
   Application Endpoint
```

**Interview:** What is Route 53?

Route 53 is an AWS DNS service used for domain registration, DNS routing, and health checks.

---

## 17. Amazon CloudFront

### What is CloudFront?
Amazon CloudFront is an AWS **Content Delivery Network (CDN)** that delivers content to users with low latency using geographically distributed edge locations.

### Key Features
- Low-latency content delivery
- Caching
- HTTPS support
- DDoS protection integration with AWS Shield
- Integration with S3 and ALB

### How It Works

```text
       User
         |
         v
    CloudFront
         |
    Edge Location
         |
         v
       Origin
    (S3 / ALB)
```

CloudFront serves cached content from an edge location when available. Otherwise, it retrieves content from the origin.

### Real-World Example
A React frontend hosted on S3 can use CloudFront to deliver static files faster to users around the world.

**Interview:** What is CloudFront?

CloudFront is an AWS CDN that caches and delivers content through edge locations to reduce latency.

---

## 18. AWS Lambda

### What is AWS Lambda?
AWS Lambda is a **serverless compute service** that runs code in response to events without requiring you to manage servers.

### Key Features
- No server management
- Automatic scaling
- Event-driven execution
- Pay-per-use pricing
- Supports multiple programming languages, including Java

### How It Works

```text
   API Gateway / S3 / Event
             |
             v
         AWS Lambda
             |
             v
       Execute Code
             |
             v
          Response
```

### Real-World Example
When a user uploads an image to an S3 bucket, a Lambda function can automatically resize that image.

### Lambda vs EC2

| EC2 | Lambda |
|---|---|
| Manage virtual servers | No server management |
| Runs continuously if configured | Runs in response to events |
| Pay for allocated resources | Pay based on execution and resources |
| More infrastructure control | Managed execution environment |

**Interview:** What is AWS Lambda?

AWS Lambda is a serverless compute service that executes code automatically in response to events without managing servers.

---

## Quick Revision

| Service | Main Purpose |
|---|---|
| Route 53 | DNS and traffic routing |
| CloudFront | CDN and content delivery |
| Lambda | Serverless code execution |