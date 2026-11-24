# 🔐 AWS IAM (Identity and Access Management)

![AWS](https://img.shields.io/badge/AWS-IAM-orange?logo=amazon-aws&logoColor=white)
![Security](https://img.shields.io/badge/Category-Security-blue)
![Level](https://img.shields.io/badge/Level-Beginner-success)

## 📌 What Is AWS IAM?

**AWS Identity and Access Management (IAM)** is a service that helps you securely control access to AWS resources.

It allows you to manage:

- 👤 Users
- 👥 Groups
- 🎭 Roles
- 📜 Policies
- 🔑 Permissions
- 🔐 Authentication and authorization

**In simple words:**

> AWS IAM determines who can access AWS resources and what actions they are allowed to perform.

## 🎯 Why Do We Need AWS IAM?

AWS IAM helps organizations:

- Control access to AWS services.
- Apply role-based permissions.
- Prevent unauthorized access.
- Follow the principle of least privilege.
- Manage application access securely.
- Separate permissions between teams and services.

## 🏗️ How AWS IAM Works

```text
                  AWS Account
                       |
                       v
                   AWS IAM
                       |
          ┌────────────┼────────────┐
          |            |            |
          v            v            v
        Users        Groups        Roles
          |            |            |
          └────────────┼────────────┘
                       |
                       v
                    Policies
                       |
                       v
                   Permissions
                       |
                       v
                AWS Resources
```

IAM evaluates permissions to determine whether a requested action is allowed or denied.

---

# 🧩 Core AWS IAM Components

## 1️⃣ IAM User

An **IAM User** represents an identity within an AWS account.

A user can have:

- Console access credentials
- Programmatic access through access keys
- Permissions through attached or inherited policies

Example:

```text
Developer
    |
    v
IAM User
    |
    v
Allowed to access S3
```

**Use case:** An individual who needs a dedicated identity in an AWS account.

**Best practice:** Prefer federation and temporary credentials for workforce access instead of creating long-term IAM users wherever possible.

## 2️⃣ IAM Group

An **IAM Group** is a collection of IAM users.

You can attach policies to a group so that its users receive common permissions.

Example:

```text
              Developers Group
                     |
          ┌──────────┼──────────┐
          |          |          |
          v          v          v
        User A    User B     User C
```

**Use case:** Assigning common permissions to multiple developers.

Important:
- Groups contain users, not other groups.
- A group is not an identity that can sign in.
- IAM roles cannot be members of IAM groups.

## 3️⃣ IAM Role

An **IAM Role** is an identity with a set of permissions that can be assumed by trusted entities.

Unlike an IAM user, a role is designed to provide temporary credentials when assumed.

Example:

```text
             EC2 Instance
                   |
                   v
                IAM Role
                   |
                   v
              S3 Permissions
                   |
                   v
              Access S3 Data
```

**Use case:** Allowing an EC2 application to access an S3 bucket without storing long-term AWS access keys on the instance.

Roles can be assumed by:
- AWS services
- IAM users
- Federated users
- Other trusted AWS accounts

## 4️⃣ IAM Policy

An **IAM Policy** is a JSON document that defines permissions.

It specifies which actions are allowed or denied on which resources, optionally under specified conditions.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-app-bucket/*"
    }
  ]
}
```

Explanation:

| Element | Meaning |
|---|---|
| Version | Policy language version |
| Effect | Allow or Deny |
| Action | AWS operation |
| Resource | Target AWS resource |
| Condition | Optional condition for access |

This policy allows reading objects from the specified bucket.

---

# 📜 Types of IAM Policies

### 1. AWS Managed Policies

Policies created and maintained by AWS.

Example:

```text
AmazonS3ReadOnlyAccess
```

### 2. Customer Managed Policies

Policies created and managed by you in your AWS account.

Useful when permissions need to be reused across identities.

### 3. Inline Policies

Policies embedded directly into a single IAM user, group, or role.

They have a one-to-one relationship with the identity to which they are attached.

### 4. Identity-Based Policies

Policies attached to IAM identities, such as users, groups, and roles.

They define what actions those identities can perform.

### 5. Resource-Based Policies

Policies attached to supported AWS resources.

Example: An S3 bucket policy that specifies which principals can access a bucket.

---

# 🔐 Authentication vs Authorization

These are two fundamental IAM concepts.

### Authentication

Authentication verifies **who you are**.

Example:

```text
Username + Password
        |
        v
Identity Verification
        |
        v
Authenticated
```

### Authorization

Authorization determines **what you are allowed to do**.

Example:

```text
Authenticated User
        |
        v
Permission Evaluation
        |
        v
Allowed / Denied
```

**Remember:**

- Authentication → Who are you?
- Authorization → What can you do?

---

# 🛡️ Principle of Least Privilege

The **Principle of Least Privilege (PoLP)** means granting only the minimum permissions required to perform a task.

Example:

A developer who only needs to download application files should receive read access instead of full S3 administrative access.

```text
        Developer
             |
             v
       Required Access
             |
             v
       Read-Only S3
             |
             v
       No Extra Access
```

Benefits:
- Reduces security risks.
- Limits accidental changes.
- Reduces the impact of compromised credentials.
- Improves access governance.

---

# 🚫 Explicit Deny vs Allow

AWS IAM follows an important permission evaluation principle:

> Explicit Deny overrides Allow.

Example:

```text
Policy A → Allow s3:GetObject
Policy B → Deny s3:GetObject
                 |
                 v
              DENIED
```

By default, access is denied unless an applicable policy allows it.

An explicit deny takes precedence over an allow.

---

# 🎭 IAM Role vs IAM User

| Feature | IAM User | IAM Role |
|---|---|---|
| Identity | Persistent identity | Assumable identity |
| Credentials | Can have long-term credentials | Uses temporary credentials when assumed |
| Main use | Individual or workload identity where needed | Delegated or temporary access |
| Example | Dedicated IAM user | EC2 application role |
| Security preference | Avoid unnecessary long-term credentials | Prefer temporary credentials |

---

# ☁️ IAM Role for EC2

One of the most important practical AWS IAM concepts.

Suppose an EC2 application needs to read files from an S3 bucket.

**Without an IAM Role:**

```text
EC2 Application
      |
      v
Hardcoded Access Keys
      |
      v
Amazon S3
```

This introduces credential-management and security risks.

**With an IAM Role:**

```text
EC2 Instance
      |
      v
IAM Role
      |
      v
Temporary Credentials
      |
      v
Amazon S3
```

The EC2 instance receives temporary credentials through its attached instance profile.

This avoids embedding long-term access keys in application code.

---

# 🔄 IAM Policy Evaluation

AWS evaluates applicable policies when a principal makes a request.

A simplified way to remember the process:

```text
AWS Request
     |
     v
Applicable Policies
     |
     v
Explicit Deny?
     |
  ┌──┴──┐
 Yes    No
  |      |
  v      v
Deny   Explicit Allow?
          |
       ┌──┴──┐
      Yes    No
       |      |
       v      v
     Allow   Deny
```

**Important:** Actual authorization can involve identity policies, resource policies, permissions boundaries, session policies, service control policies (SCPs), and other controls. The applicable policy types depend on the request and account setup.

---

# 🏢 AWS IAM Real-World Example

Suppose a company has three teams:

- Developers
- Testers
- Administrators

Each team requires different permissions.

| Team | Example Permissions |
|---|---|
| Developers | Access application resources and selected S3 objects |
| Testers | Read test environments and upload test results |
| Administrators | Manage approved AWS resources |

Possible design:

```text
                  AWS Account
                       |
                       v
                    IAM
                       |
          ┌────────────┼────────────┐
          |            |            |
          v            v            v
     Developers     Testers     Admins
          |            |            |
          v            v            v
      Dev Policy   Test Policy  Admin Policy
```

This makes permission management easier and supports least privilege.

---

# 🔗 AWS IAM vs Enterprise IAM

AWS IAM and Enterprise IAM are related, but they are not the same thing.

| AWS IAM | Enterprise IAM |
|---|---|
| Manages access to AWS resources | Manages identities and access across an organization |
| AWS users, roles, policies | Employees, contractors, applications |
| AWS permission management | Joiner-Mover-Leaver lifecycle |
| EC2, S3, RDS access | SSO, MFA, provisioning, federation |
| AWS authorization | Enterprise identity governance |

Examples of enterprise IAM technologies include:
- Microsoft Entra ID
- Okta
- SailPoint
- Active Directory

---

# 🛡️ AWS IAM Best Practices

1. Enable MFA for privileged identities.
2. Follow the principle of least privilege.
3. Prefer IAM roles and temporary credentials for workloads.
4. Avoid hardcoding AWS access keys.
5. Do not use the root user for everyday operations.
6. Review unused users, roles, policies, and credentials.
7. Use strong password and credential-management practices.
8. Monitor account activity using AWS CloudTrail.
9. Rotate or replace long-term credentials when they are necessary.
10. Use IAM Access Analyzer to help identify unintended access.

---

# 🎤 Interview Questions

### 1. What is AWS IAM?

AWS IAM is a service that manages authentication and authorization for access to AWS resources.

### 2. What are the main components of IAM?

IAM Users, Groups, Roles, and Policies.

### 3. What is the difference between an IAM user and an IAM role?

An IAM user is a persistent identity, while an IAM role is an assumable identity that provides temporary credentials.

### 4. What is an IAM policy?

An IAM policy is a JSON document that defines permissions for AWS identities or resources.

### 5. What is the principle of least privilege?

It means granting only the minimum permissions required to perform a task.

### 6. What happens when an explicit Deny and Allow conflict?

An explicit Deny takes precedence over an Allow.

### 7. Why should we use IAM roles for EC2?

They provide temporary credentials to applications without requiring hardcoded long-term access keys.

### 8. What is MFA?

Multi-Factor Authentication adds another verification factor beyond a password or primary credential.

### 9. What is the difference between authentication and authorization?

Authentication verifies identity, while authorization determines permitted actions.

### 10. What is an S3 bucket policy?

It is a resource-based policy that controls access to an S3 bucket and its objects.

### 11. What is AWS CloudTrail?

CloudTrail records AWS account activity and API events, helping with auditing, security investigations, and governance.

### 12. What is IAM Access Analyzer?

It helps identify resources that are shared with external principals or otherwise have access that may need review.

---

# 📝 Quick Revision

```text
                  AWS IAM
                     |
        ┌────────────┼────────────┐
        |            |            |
        v            v            v
      Users        Groups        Roles
        |            |            |
        └────────────┼────────────┘
                     |
                     v
                  Policies
                     |
                     v
                Permissions
                     |
                     v
               AWS Resources
```

### Remember These Points

```text
IAM User       → Persistent Identity
IAM Group      → Collection of Users
IAM Role       → Assumable Identity
IAM Policy     → Permission Document
Authentication → Verify Identity
Authorization  → Check Permissions
MFA            → Additional Authentication Factor
PoLP           → Minimum Required Access
Explicit Deny  → Overrides Allow
CloudTrail     → Account Activity Logging
```

## 🔑 One-Line Interview Answer

> AWS IAM is a security service that controls who can access AWS resources and what actions they can perform using users, groups, roles, and policies.