# 🪣 Amazon S3 (Simple Storage Service)

![AWS](https://img.shields.io/badge/AWS-S3-orange?logo=amazon-aws&logoColor=white)
![Storage](https://img.shields.io/badge/Category-Storage-blue)
![Level](https://img.shields.io/badge/Level-Beginner-success)

## 📌 What Is Amazon S3?

**Amazon Simple Storage Service (S3)** is an object storage service provided by AWS.

It allows you to store and retrieve data such as images, videos, documents, backups, logs, and application files.

**In simple words:**

> Amazon S3 is cloud storage where you can store and access files over the internet or through AWS services.

## 🎯 Why Do We Need Amazon S3?

Amazon S3 is useful for:

- 🖼️ Storing images and videos
- 📄 Storing documents and PDFs
- 💾 Application backups
- 📊 Storing logs and datasets
- 🌐 Hosting static website files
- 🤖 Storing AI/ML training datasets
- 🔄 Sharing data between applications and services

## 🏗️ How Amazon S3 Works

S3 stores data as objects inside buckets.

```text
             AWS Account
                  |
                  v
              S3 Bucket
                  |
          ┌───────┼────────┐
          |       |        |
          v       v        v
       Image    PDF      Video
       Object   Object   Object
```

## 🧩 Important S3 Concepts

### 1. Bucket

A **bucket** is a container used to store objects in Amazon S3.

Example:

```text
my-application-storage
```

A bucket name must be globally unique within the AWS partition.

### 2. Object

An **object** is an individual file stored in an S3 bucket.

An object consists of:

- Object data (file content)
- Object key (its name and path-like identifier)
- Metadata
- Optional version ID

Example:

```text
my-application-storage/
    |
    ├── images/
    │     ├── profile.png
    │     └── logo.png
    |
    ├── documents/
    │     ├── resume.pdf
    │     └── report.pdf
    |
    └── videos/
          └── demo.mp4
```

**Important:** S3 is object storage, not a traditional file system. The apparent folders are generally created using prefixes in object keys.

### 3. Object Key

An object key uniquely identifies an object within its bucket.

Example:

```text
images/profile.png
documents/resume.pdf
```

### 4. Region

An S3 bucket is created in a selected AWS Region.

Choose a Region based on:

- User location
- Latency requirements
- Compliance requirements
- Data residency
- Cost

## 📦 S3 Storage Classes

S3 provides different storage classes depending on access frequency, availability, retrieval requirements, and cost.

### 1. S3 Standard

Designed for frequently accessed data.

Suitable for:
- Website images
- Application files
- Frequently accessed documents

### 2. S3 Intelligent-Tiering

Automatically moves objects between access tiers based on changing access patterns, with monitoring and automation charges.

Suitable for:
- Data with unpredictable access patterns
- Large datasets
- Applications where access frequency changes

### 3. S3 Standard-IA

IA means **Infrequent Access**.

Suitable for:
- Backups
- Disaster recovery files
- Data accessed occasionally

It has a minimum storage duration charge and retrieval charges.

### 4. S3 One Zone-IA

Stores data in a single Availability Zone.

Suitable for:
- Re-creatable data
- Secondary backup copies
- Infrequently accessed data that can tolerate the loss of one AZ

### 5. S3 Glacier Instant Retrieval

Designed for archival data that is rarely accessed but needs millisecond retrieval.

### 6. S3 Glacier Flexible Retrieval

Designed for archive data that can tolerate retrieval delays.

### 7. S3 Glacier Deep Archive

Designed for long-term archival data with the lowest storage cost among these common S3 classes, but slower retrieval.

## 📊 Storage Class Comparison

| Storage Class | Access Pattern | Typical Use |
|---|---|---|
| Standard | Frequent | Application files |
| Intelligent-Tiering | Variable | Changing access patterns |
| Standard-IA | Infrequent | Backups |
| One Zone-IA | Infrequent | Re-creatable data |
| Glacier Instant Retrieval | Rare | Fast-access archives |
| Glacier Flexible Retrieval | Rare | Long-term archives |
| Glacier Deep Archive | Very rare | Long-term retention |

## 🔐 S3 Security

Security is one of the most important parts of Amazon S3.

### 1. Bucket Policy

A bucket policy is a resource-based JSON policy attached to an S3 bucket.

It controls which principals can perform actions on the bucket and its objects.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:root"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-application-storage/*"
    }
  ]
}
```

This is an illustrative policy. Replace the account ID and bucket name with actual values before use.

### 2. IAM Policy

An IAM identity policy controls which S3 actions an IAM user or role can perform.

For example:

- `s3:GetObject` — read an object
- `s3:PutObject` — upload an object
- `s3:DeleteObject` — delete an object
- `s3:ListBucket` — list objects in a bucket

### 3. Block Public Access

S3 provides Block Public Access settings at account and bucket levels.

Best practice:

> Keep public access blocked unless public access is explicitly required and carefully configured.

### 4. Encryption

S3 supports encryption at rest.

Common options include:

- SSE-S3 — S3-managed encryption keys
- SSE-KMS — AWS KMS-managed keys
- SSE-C — customer-provided encryption keys

HTTPS can be used to protect data in transit.

## 🔄 S3 Versioning

**Versioning** maintains multiple versions of an object in a bucket.

If you upload a file with the same key again, S3 can preserve the previous version.

Example:

```text
              report.pdf
                  |
          ┌───────┼────────┐
          |       |        |
          v       v        v
        v1       v2       v3
```

Benefits:

- Recover previous object versions
- Protect against accidental overwrites
- Help recover from accidental deletions

**Important:** Versioning does not replace backups. It can increase storage costs, and deleting an object in a versioned bucket generally creates a delete marker rather than permanently removing all versions.

## 🔄 Lifecycle Policies

S3 Lifecycle policies automatically transition or expire objects based on rules.

Example:

```text
Upload File
     |
     v
S3 Standard
     |
     | After 30 Days
     v
S3 Standard-IA
     |
     | After 90 Days
     v
S3 Glacier
     |
     | After Retention Period
     v
Expiration
```

Actual transition timing depends on the selected storage classes and their minimum storage duration requirements.

## 🌐 Static Website Hosting

Amazon S3 can host static website content.

Suitable for:

- HTML
- CSS
- JavaScript
- Static React builds

Architecture:

```text
           User Browser
                |
                v
             Internet
                |
                v
            Amazon S3
                |
        ┌───────┼────────┐
        |       |        |
       HTML    CSS      JS
```

For production websites, consider CloudFront with a private S3 origin using Origin Access Control (OAC).

## ☕ Spring Boot + S3 Example

Suppose you are building a Job Portal application.

Users upload their resumes in PDF format.

Instead of storing the files directly inside your application server, you can store them in S3.

```text
             React Frontend
                   |
                   v
             Spring Boot API
                   |
                   v
              Amazon S3
                   |
          ┌────────┼────────┐
          |        |        |
        Resume   Profile   Documents
          PDF     Image      PDF
```

Typical upload flow:

1. User uploads a resume.
2. React sends the file to the Spring Boot backend.
3. Spring Boot validates the file and user permissions.
4. Backend uploads the object to S3.
5. Backend stores the object key and metadata in the database.
6. Authorized users retrieve the file through a controlled access mechanism.

**Best practice:** Store file metadata and object keys in your database rather than storing large files directly in database columns.

## ⚖️ S3 vs EBS vs EFS

| Feature | S3 | EBS | EFS |
|---|---|---|---|
| Storage type | Object | Block | File |
| Main use | Files and objects | EC2 disks | Shared file systems |
| Access | API/HTTP | Attached to EC2 | Network file system |
| Typical use | Images, backups | OS, databases | Shared application files |

Remember:

- S3 → Object storage
- EBS → Block storage
- EFS → Shared file storage

## 🎤 Interview Questions

### 1. What is Amazon S3?

Amazon S3 is an object storage service used to store and retrieve files and other data.

### 2. What is an S3 bucket?

An S3 bucket is a container that stores objects.

### 3. What is an S3 object?

An object is an individual data item stored in a bucket, consisting of data, a key, and metadata.

### 4. What is S3 Versioning?

Versioning preserves multiple versions of an object to help recover from accidental overwrites and deletions.

### 5. What is an S3 Lifecycle Policy?

It automatically transitions or expires objects based on configured rules.

### 6. What is the difference between S3 Standard and S3 Glacier?

S3 Standard is designed for frequently accessed data, while Glacier classes are designed for archival data with different retrieval characteristics.

### 7. What is a bucket policy?

A bucket policy is a resource-based JSON policy that controls access to an S3 bucket and its objects.

### 8. What is the difference between IAM policy and bucket policy?

An IAM policy is attached to an identity, while a bucket policy is attached to the S3 bucket.

### 9. What is S3 Versioning used for?

It helps preserve earlier object versions and recover from accidental changes or deletions.

### 10. Can we host a website using S3?

Yes. S3 can host static website content such as HTML, CSS, and JavaScript files.

### 11. What is the difference between EBS and S3?

EBS provides block storage for EC2, whereas S3 provides object storage accessible through APIs.

### 12. What is a presigned URL?

A presigned URL provides temporary access to a specific S3 operation, such as uploading or downloading an object, without sharing AWS credentials.

## 📝 Quick Revision

```text
                Amazon S3
                    |
          ┌─────────┼─────────┐
          |         |         |
          v         v         v
        Bucket    Object   Storage Class
          |         |         |
          |         |         ├── Standard
          |         |         ├── Intelligent-Tiering
          |         |         ├── Standard-IA
          |         |         └── Glacier
          |         |
          v         v
       Versioning  Metadata
          |
          v
      Lifecycle Policy
          |
          v
       Encryption
```

### Remember These Points

```text
S3          → Object Storage
Bucket      → Container
Object      → Stored File
Versioning  → Multiple Object Versions
Lifecycle   → Automatic Transition/Expiration
SSE-S3      → S3-Managed Encryption
SSE-KMS     → KMS-Managed Encryption
Bucket Policy → Resource-Based Access Control
Presigned URL → Temporary Access
```

## 🔑 One-Line Interview Answer

> Amazon S3 is a scalable object storage service that allows applications to store, retrieve, secure, and manage data using buckets and objects.