# AWS Concepts – Auto Scaling, RDS & DynamoDB

# 13. Amazon EC2 Auto Scaling

## 1. What is EC2 Auto Scaling?

Amazon EC2 Auto Scaling is an AWS service that automatically increases or decreases the number of EC2 instances based on application demand.

It helps maintain application availability while optimizing infrastructure costs.

### Why do we need Auto Scaling?

Imagine an e-commerce application:

- Normal traffic: 2 EC2 instances are sufficient.
- Festival sale: Traffic increases significantly.
- After the sale: Traffic decreases.

Instead of manually launching or terminating EC2 instances, Auto Scaling handles this automatically.

## 2. How Auto Scaling Works

```text
             Incoming Traffic
                    |
                    v
              Load Balancer
                    |
                    v
             Auto Scaling Group
                    |
          ---------------------
          |         |         |
          v         v         v
        EC2-1     EC2-2     EC2-3
```

When traffic increases, Auto Scaling can launch additional instances. When traffic decreases, it can terminate unnecessary instances.

## 3. Important Components

### A. Auto Scaling Group (ASG)

An Auto Scaling Group manages a collection of EC2 instances.

It maintains the desired number of instances according to your configuration.

### B. Minimum Capacity

The minimum number of EC2 instances that should run.

Example: 2 instances.

### C. Desired Capacity

The preferred number of EC2 instances that Auto Scaling should maintain.

Example: 3 instances.

### D. Maximum Capacity

The maximum number of EC2 instances that Auto Scaling can launch.

Example: 5 instances.

### E. Launch Template

A Launch Template defines how new EC2 instances should be created.

It can contain:
- AMI ID
- Instance type
- Key pair
- Security groups
- Storage configuration
- User data

## 4. Auto Scaling Example

Suppose your configuration is:

| Setting | Value |
|---|---:|
| Minimum Capacity | 2 |
| Desired Capacity | 3 |
| Maximum Capacity | 5 |

During normal traffic, Auto Scaling maintains 3 instances.

When traffic increases, it may scale out to 5 instances.

When traffic decreases, it may scale in to 2 or 3 instances depending on the scaling policy.

## 5. Types of Scaling

| Type | Meaning |
|---|---|
| Dynamic Scaling | Adjusts capacity based on metrics or policies |
| Scheduled Scaling | Changes capacity at predefined times |
| Predictive Scaling | Uses traffic forecasts to plan capacity |

### Scale Out vs Scale In

- Scale Out: Increase the number of EC2 instances.
- Scale In: Decrease the number of EC2 instances.

## 6. Auto Scaling with CloudWatch

CloudWatch monitors metrics such as CPU utilization.

Example:

```text
CPU Utilization > 70%
          |
          v
CloudWatch Alarm
          |
          v
Auto Scaling Policy
          |
          v
Launch EC2 Instance
```

When CPU utilization crosses a configured threshold, a scaling policy can increase capacity.

## 7. Auto Scaling Best Practices

- Use multiple Availability Zones.
- Configure minimum, desired, and maximum capacity carefully.
- Use Launch Templates.
- Monitor CloudWatch metrics.
- Configure health checks.
- Use scaling policies appropriate to workload patterns.
- Combine Auto Scaling with an Elastic Load Balancer.

## 8. Interview Questions

**Q1. What is EC2 Auto Scaling?**

It is an AWS service that automatically adjusts the number of EC2 instances based on demand.

**Q2. What is an Auto Scaling Group?**

An ASG manages EC2 instances and maintains the desired capacity.

**Q3. What is the difference between Scale Out and Scale In?**

Scale Out increases the number of instances, whereas Scale In decreases the number.

**Q4. What is a Launch Template?**

It defines the configuration used to launch EC2 instances.

**Q5. What is the difference between minimum, desired, and maximum capacity?**

Minimum is the lowest capacity, desired is the target capacity, and maximum is the highest permitted capacity.

---

# 14. Amazon RDS (Relational Database Service)

## 1. What is Amazon RDS?

Amazon RDS is a managed relational database service provided by AWS.

It allows developers to create, operate, and scale relational databases without managing the underlying database infrastructure themselves.

AWS handles many administrative tasks, including:
- Database backups
- Software patching
- Monitoring
- Automated maintenance
- Recovery options

## 2. Supported Database Engines

Amazon RDS supports several relational database engines:

1. MySQL
2. PostgreSQL
3. MariaDB
4. Oracle
5. Microsoft SQL Server
6. Amazon Aurora

## 3. How Amazon RDS Works

```text
          Spring Boot Application
                    |
                    v
                Amazon RDS
                    |
          ---------------------
          |         |         |
          v         v         v
        MySQL   PostgreSQL   Oracle
```

A Spring Boot application connects to RDS using a database endpoint, port, username, password, and database name.

## 4. Important RDS Features

### A. Automated Backups

RDS can automatically back up databases and retain transaction logs to support point-in-time recovery within the configured backup retention period.

### B. Multi-AZ Deployment

Multi-AZ deployments provide high availability.

AWS maintains a standby database in another Availability Zone and can perform failover when required.

```text
           Spring Boot Application
                     |
                     v
                Amazon RDS
                     |
             ----------------
             |              |
             v              v
         Primary DB      Standby DB
         AZ-1            AZ-2
```

The standby is primarily for failover, not ordinary read traffic.

### C. Read Replicas

Read replicas help scale read-heavy workloads.

```text
          Spring Boot Application
                     |
                     v
                Primary DB
                     |
              ---------------
              |             |
              v             v
         Read Replica 1  Read Replica 2
```

Read replicas can serve read queries, reducing the read workload on the primary database.

### D. Storage Scaling

RDS supports storage scaling for supported database configurations.

## 5. Multi-AZ vs Read Replica

| Feature | Multi-AZ | Read Replica |
|---|---|---|
| Main purpose | High availability | Read scalability |
| Primary use | Failover | Read queries |
| Standby/readable | Depends on deployment type | Yes |
| Replication | Synchronous for supported Multi-AZ configurations | Asynchronous |
| Typical use | Disaster recovery | Read-heavy applications |

## 6. RDS with Spring Boot

Example `application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://your-rds-endpoint:5432/mydb
spring.datasource.username=admin
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
```

**Important:** Never hardcode production database passwords. Use AWS Secrets Manager or another secure secrets-management approach.

## 7. RDS vs Self-Managed Database on EC2

| Amazon RDS | Database on EC2 |
|---|---|
| Managed service | Self-managed |
| Automated maintenance options | Manual maintenance |
| Managed backup options | Configure backups yourself |
| Less infrastructure administration | More infrastructure control |
| Easier operational management | More administrative responsibility |

## 8. RDS Best Practices

- Use private subnets for database instances.
- Restrict database access using security groups.
- Enable automated backups.
- Consider Multi-AZ for production availability.
- Use read replicas for read-heavy workloads.
- Store credentials securely.
- Monitor database performance using CloudWatch.
- Enable encryption at rest and in transit where appropriate.

## 9. Interview Questions

**Q1. What is Amazon RDS?**

Amazon RDS is a managed relational database service that simplifies database setup, operation, and maintenance.

**Q2. Which database engines are supported by RDS?**

MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, and Amazon Aurora.

**Q3. What is Multi-AZ?**

Multi-AZ provides high availability by maintaining a standby database in another Availability Zone for supported deployments.

**Q4. What is a Read Replica?**

A Read Replica is a database copy used to serve read queries and reduce read load on the primary database.

**Q5. What is the difference between Multi-AZ and Read Replica?**

Multi-AZ primarily provides availability and failover, while Read Replicas primarily improve read scalability.

---

# 15. Amazon DynamoDB

## 1. What is Amazon DynamoDB?

Amazon DynamoDB is a fully managed, serverless NoSQL database service provided by AWS.

It is designed for applications that require:
- Low-latency data access
- High scalability
- Flexible data models
- High availability
- Large-scale workloads

Unlike relational databases, DynamoDB does not require traditional tables with fixed relational schemas.

## 2. SQL vs NoSQL

| SQL Database | NoSQL Database |
|---|---|
| Relational | Non-relational |
| Tables and rows | Tables with items and attributes |
| Structured schema | Flexible item attributes |
| SQL queries | Key-based and other supported access patterns |
| Example: PostgreSQL | Example: DynamoDB |

## 3. How DynamoDB Works

```text
          Spring Boot Application
                    |
                    v
               DynamoDB
                    |
              ------------
              |          |
              v          v
          Users Table  Orders Table
```

DynamoDB stores data as items containing attributes.

## 4. Important DynamoDB Components

### A. Table

A table is a collection of data.

Example: `Users`

### B. Item

An item is an individual record in a table.

Example:

```json
{
  "userId": "101",
  "name": "Sunny",
  "email": "sunny@example.com",
  "city": "Noida"
}
```

### C. Attribute

An attribute is a data element associated with an item.

Examples:
- userId
- name
- email
- city

### D. Primary Key

A primary key uniquely identifies an item.

DynamoDB supports two primary key types:

**1. Partition Key**

A single attribute used to determine the partition where an item is stored.

**2. Composite Primary Key**

A combination of:
- Partition Key
- Sort Key

Example:

| userId (Partition Key) | orderId (Sort Key) |
|---|---|
| 101 | ORD001 |
| 101 | ORD002 |
| 102 | ORD003 |

## 5. DynamoDB Indexes

Indexes help retrieve data using alternative access patterns.

### A. Global Secondary Index (GSI)

A GSI can use a different partition key and optional sort key from the table's primary key.

Example: Search users by email when the table's primary key is `userId`.

### B. Local Secondary Index (LSI)

An LSI uses the same partition key as the table but a different sort key.

It must be created when the table is created.

## 6. DynamoDB Capacity Modes

### A. On-Demand Capacity

- Automatically handles changing workloads.
- No need to provision read/write capacity in advance.
- Charges based on actual request usage.

### B. Provisioned Capacity

- You specify read and write capacity.
- Can use Auto Scaling to adjust capacity.
- Suitable when workloads are predictable.

## 7. DynamoDB vs RDS

| Feature | DynamoDB | RDS |
|---|---|---|
| Database type | NoSQL | Relational SQL |
| Schema | Flexible | Structured |
| Scaling | Managed horizontal scaling | Depends on engine and configuration |
| Querying | Key-based access and indexes | SQL queries |
| Best for | High-scale key-value/document workloads | Relational data and joins |
| Management | Fully managed, serverless | Managed relational database |

## 8. DynamoDB with Spring Boot

A Spring Boot application can integrate with DynamoDB using the AWS SDK for Java.

Example dependency:

```xml
<dependency>
    <groupId>software.amazon.awssdk</groupId>
    <artifactId>dynamodb</artifactId>
</dependency>
```

Example Java client:

```java
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.dynamodb.DynamoDbClient;

public class DynamoDBConfig {
    public static DynamoDbClient createClient() {
        return DynamoDbClient.builder()
                .region(Region.AP_SOUTH_1)
                .build();
    }
}
```

The SDK uses the configured AWS credential provider chain. For applications running on EC2 or other AWS compute services, prefer IAM roles over hardcoded access keys.

## 9. DynamoDB Best Practices

- Design tables around application access patterns.
- Choose partition keys with good distribution.
- Avoid hot partitions.
- Use GSIs and LSIs where appropriate.
- Use on-demand capacity for unpredictable workloads.
- Use provisioned capacity for predictable workloads.
- Enable point-in-time recovery when required.
- Apply least-privilege IAM permissions.
- Use encryption and secure access controls.

## 10. Real-World Use Cases

DynamoDB is commonly used for:

- Shopping cart data
- User sessions
- Gaming leaderboards
- IoT device data
- Real-time application metadata
- High-scale key-value workloads

## 11. Interview Questions

**Q1. What is DynamoDB?**

DynamoDB is a fully managed, serverless NoSQL database service designed for scalable, low-latency applications.

**Q2. What is the difference between SQL and NoSQL?**

SQL databases use relational tables and structured schemas. NoSQL databases support non-relational data models and flexible item attributes.

**Q3. What is a Partition Key?**

It is the primary key attribute used to determine the partition where an item is stored.

**Q4. What is a Sort Key?**

It is an optional key used with a partition key to organize and identify items within the same partition-key value.

**Q5. What is GSI?**

A Global Secondary Index allows querying a table using a different key structure.

**Q6. What is LSI?**

A Local Secondary Index uses the same partition key as the table but a different sort key.

**Q7. What is the difference between RDS and DynamoDB?**

RDS is a managed relational database service, while DynamoDB is a managed NoSQL database service.

**Q8. What are DynamoDB capacity modes?**

On-Demand and Provisioned capacity.

---

# Final Quick Revision

| AWS Service | Main Purpose |
|---|---|
| EC2 Auto Scaling | Automatically adjusts EC2 instance count |
| Amazon RDS | Managed relational database |
| Amazon DynamoDB | Managed NoSQL database |

**Learning Tip:** Understand the difference between RDS and DynamoDB, Multi-AZ and Read Replicas, and ELB and Auto Scaling. These are important AWS interview topics.