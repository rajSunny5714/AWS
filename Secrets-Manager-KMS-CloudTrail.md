
# AWS Concepts – Secrets Manager, KMS & CloudTrail

## 28. AWS Secrets Manager

### What is Secrets Manager?
AWS Secrets Manager is a service used to securely store, manage, retrieve, and rotate sensitive information such as passwords, API keys, and database credentials.

### Key Features
- Secure secret storage.
- Automatic secret rotation.
- Integration with RDS.
- IAM-based access control.
- Encryption using AWS KMS.

### How It Works

```text
Spring Boot Application
          |
          v
  AWS Secrets Manager
          |
          v
   Database Credentials
          |
          v
      Amazon RDS
```

### Real-World Example
Your Spring Boot application connects to an RDS PostgreSQL database.

Instead of hardcoding database passwords in `application.properties`, store credentials in Secrets Manager and retrieve them securely at runtime.

### Interview Questions

**Q1. What is AWS Secrets Manager?**

It is an AWS service used to securely store, retrieve, and rotate sensitive information.

**Q2. What is secret rotation?**

Secret rotation automatically changes credentials periodically to reduce the risk of unauthorized access.

**Q3. Secrets Manager vs Parameter Store?**

Secrets Manager is designed for managing secrets and supports built-in rotation. Parameter Store stores configuration values and can also store encrypted values.

---

## 29. AWS KMS (Key Management Service)

### What is KMS?
AWS Key Management Service is used to create and manage cryptographic keys for encrypting and decrypting data.

### Key Features
- Centralized encryption key management.
- Data encryption and decryption.
- Integration with S3, EBS, RDS, and other AWS services.
- IAM-based access control.
- Key rotation options.

### How It Works

```text
      Application / AWS Service
                 |
                 v
              AWS KMS
                 |
                 v
          Encryption Key
                 |
                 v
          Encrypted Data
```

### Real-World Example
Your application stores customer documents in Amazon S3.

You enable server-side encryption using AWS KMS (SSE-KMS). KMS manages the encryption keys used by S3 to protect stored objects.

### Important Terms
- **Customer Managed Key:** A KMS key that you create and manage.
- **AWS Managed Key:** A KMS key managed by AWS for a particular service.
- **Envelope Encryption:** Encrypts data using a data key, while KMS protects that data key.

### Interview Questions

**Q1. What is AWS KMS?**

KMS is an AWS service used to create and manage cryptographic keys for data encryption.

**Q2. What is encryption?**

Encryption converts readable data into an unreadable format to protect it from unauthorized access.

**Q3. What is the difference between Secrets Manager and KMS?**

Secrets Manager stores and manages sensitive information, while KMS manages cryptographic keys used for encryption and decryption.

---

## 30. AWS CloudTrail

### What is CloudTrail?
AWS CloudTrail is a service that records and monitors API activity and account actions across your AWS environment.

It helps with auditing, security investigations, and compliance.

### Key Features
- Records AWS API activity.
- Tracks user and role actions.
- Stores event history.
- Supports security investigations.
- Integrates with CloudWatch and S3.

### How It Works

```text
    AWS Account Activity
             |
             v
        CloudTrail
             |
             v
       Event History
             |
       -------------
       |           |
       v           v
   Security     S3 Bucket
   Auditing     (Logs)
```

### Real-World Example
Suppose someone accidentally deletes an S3 bucket.

CloudTrail can help identify:
- Who performed the action.
- Which API operation was called.
- When the action occurred.
- Which AWS identity was involved.

### Important Terms
- **Event History:** View recent management events.
- **Trail:** Configuration that delivers events to destinations such as S3.
- **Management Events:** Record management operations such as creating or deleting resources.
- **Data Events:** Record data-level operations such as accessing S3 objects.

### Interview Questions

**Q1. What is AWS CloudTrail?**

CloudTrail records AWS account activity and API calls for auditing and security monitoring.

**Q2. What is the difference between CloudWatch and CloudTrail?**

CloudWatch monitors metrics, logs, and alarms, while CloudTrail records AWS account activity and API events.

**Q3. What are Management Events?**

They record management operations performed on AWS resources, such as creating an EC2 instance or deleting an S3 bucket.

**Q4. What are Data Events?**

They record data-level operations, such as reading or writing S3 objects. They generally require explicit configuration.

---

## Quick Revision

| Service | Main Purpose |
|---|---|
| Secrets Manager | Store and rotate secrets |
| KMS | Manage encryption keys |
| CloudTrail | Track AWS account activity |

## Real-World Project Connection

For a secure Spring Boot application:

1. Store database passwords in Secrets Manager.
2. Use KMS for encryption key management.
3. Use CloudTrail to audit AWS API activity.

## Completed Topics: 30 / 36

## Next Topics

1. AWS WAF
2. AWS CodePipeline
3. AWS CodeBuild
