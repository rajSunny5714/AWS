
# AWS Concepts – WAF, CodePipeline & CodeBuild

## 31. AWS WAF (Web Application Firewall)

### What is AWS WAF?
AWS WAF is a web application firewall that helps protect applications from common web attacks and unwanted HTTP/HTTPS traffic.

### Key Features
- SQL Injection protection.
- Cross-Site Scripting (XSS) protection.
- IP-based traffic filtering.
- Rate-based rules to limit requests.
- Integration with CloudFront, ALB and API Gateway.

### How It Works

```text
       Internet Users
             |
             v
          AWS WAF
             |
       -------------
       |           |
       v           v
   Allowed       Blocked
   Requests      Requests
       |
       v
   Application
```

### Real-World Example
Suppose your Spring Boot application receives thousands of suspicious requests from one IP address.

You configure AWS WAF rate-based rules to limit excessive requests and protect your application.

### Interview Questions

**Q1. What is AWS WAF?**

AWS WAF is a web application firewall used to filter HTTP/HTTPS requests and protect applications from common web exploits.

**Q2. What is SQL Injection?**

SQL Injection is an attack where malicious SQL statements are inserted into application inputs to manipulate database queries.

**Q3. What is the difference between WAF and Security Groups?**

WAF filters HTTP/HTTPS requests at the application layer, while Security Groups control network traffic at the instance or resource level.

---

## 32. AWS CodePipeline

### What is CodePipeline?
AWS CodePipeline is a continuous delivery service that automates the software release process.

It connects different stages of a CI/CD pipeline to build, test, and deploy applications.

### Key Features
- Automated release pipelines.
- Source control integration.
- Build and test automation.
- Deployment automation.
- Integration with CodeBuild and CodeDeploy.

### How It Works

```text
   GitHub Repository
          |
          v
     CodePipeline
          |
          v
      CodeBuild
          |
          v
      CodeDeploy
          |
          v
     Application
```

### Real-World Example
You push new Spring Boot code to GitHub.

CodePipeline automatically starts the pipeline, triggers CodeBuild to compile and test the application, and then deploys the successful build using CodeDeploy.

### Interview Questions

**Q1. What is AWS CodePipeline?**

It is a CI/CD service that automates the stages of application release.

**Q2. What are the main stages of CodePipeline?**

Source, Build, Test, and Deploy.

**Q3. Can CodePipeline integrate with GitHub?**

Yes, it can integrate with GitHub as a source provider.

---

## 33. AWS CodeBuild

### What is CodeBuild?
AWS CodeBuild is a fully managed build service that compiles source code, runs tests, and produces build artifacts.

### Key Features
- No build server management.
- Automated compilation.
- Unit and integration testing.
- Docker image building.
- Integration with CodePipeline.

### How It Works

```text
    Source Code
         |
         v
     CodeBuild
         |
    -----------
    |         |
    v         v
  Build     Testing
    |         |
    -----------
         |
         v
   Build Artifact
```

### Real-World Example
You have a Spring Boot project in GitHub.

CodeBuild can:
1. Download source code.
2. Run `mvn clean package`.
3. Execute unit tests.
4. Generate a JAR file.
5. Store the build artifact in S3 or another configured destination.

### Example buildspec.yml

```yaml
version: 0.2

phases:
  build:
    commands:
      - mvn clean package

artifacts:
  files:
    - target/*.jar
```

### Interview Questions

**Q1. What is AWS CodeBuild?**

CodeBuild is a managed service that compiles code, runs tests, and generates build artifacts.

**Q2. What is buildspec.yml?**

It is a YAML file that defines the build commands, phases, and artifacts for CodeBuild.

**Q3. CodeBuild vs CodePipeline?**

CodeBuild handles building and testing code, whereas CodePipeline orchestrates the complete CI/CD workflow.

---

## Quick Revision

| Service | Main Purpose |
|---|---|
| AWS WAF | Web application protection |
| CodePipeline | CI/CD workflow automation |
| CodeBuild | Build and test applications |

## Real-World Project Connection

For a Spring Boot microservices project:

1. AWS WAF protects the application from malicious web requests.
2. CodePipeline automates the release workflow.
3. CodeBuild compiles code and executes tests.

## Completed Topics: 33 / 36

## Next Topics

1. AWS CodeDeploy
2. AWS Step Functions
3. AWS EventBridge
