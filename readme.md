
# 🏥 Disaster Recovery Architecture with Cross-Region Replication & Automated Failover

---

## 📌 Project Title

**Production-Grade Disaster Recovery Architecture on AWS**

---

## 📖 Project Overview

This project implements a **highly available and disaster-resilient architecture** for a healthcare application storing sensitive patient data.

The solution ensures:

* Cross-region data replication
* Automated DNS failover
* Minimal downtime
* Near-zero data loss
* Compliance-ready infrastructure

Primary Region: Asia Pacific (Mumbai)
Disaster Recovery Region: Asia Pacific (Singapore)

---

# 🏗 Architecture Design

## 🖼 Architecture Diagram

![](/img/architecturalcrossresgion.png)

---

# ☁️ AWS Services Used

The following AWS services were used to build this Disaster Recovery solution:

---

## 1️⃣ Amazon EC2

Purpose:

* Hosts the web application
* Runs in both Primary and DR regions
* Serves user requests

![](/img/primaryappec2.png)
![](/img/dbappec2.png)

---

## 2️⃣ Amazon RDS

Purpose:

* Primary database in Mumbai
* Cross-region Read Replica in Singapore
* Promoted during failover

![](/img/rds.png)
![](/img/dbreplication.png)

---

## 3️⃣ Amazon S3

Purpose:

* Stores patient files and static content
* Cross-Region Replication enabled
* Versioning enabled for protection

![](/img/s3.png)

---

## 4️⃣ Amazon Route 53

Purpose:

* DNS management
* Health check monitoring
* Automatic failover routing

![](/img/route53.png)

---

## 5️⃣ AWS Identity and Access Management

Purpose:

* S3 replication role
* Secure access management
* Least privilege policies
![](/img/iam.png)

## 7️⃣ Amazon Virtual Private Cloud

Purpose:

* Isolated network environment
* Separate VPC in each region
* Public subnet for EC2
* Secure architecture

![](/img/primaryvpc.png)
![](/img/drvpc.png)

---

# 🔁 Cross-Region Replication Details

### S3 Replication

* Versioning enabled on both buckets
* IAM replication role configured
* Automatic object replication to DR region

### RDS Replication

* Cross-region read replica
* Asynchronous replication
* Replica promotion during failure

---

# 🌐 Automated Failover Strategy

Failover Method:

* Route 53 Health Check monitors Primary EC2
* If unhealthy → Traffic automatically shifts to DR EC2
* RDS replica promoted to primary
* Application reconnects to new database endpoint

Failover Type:
Warm Standby Strategy

---

# 🎯 RTO & RPO

## RTO (Recovery Time Objective)

Target: **< 10 Minutes**

Measured from:

* Primary region failure
* Until application restored in DR region

Actual Observed:
~7 minutes

---

## RPO (Recovery Point Objective)

Target: **Near Zero**

Reason:

* S3 near real-time replication
* RDS replication lag minimal (few seconds)

Observed Data Loss:
None

---

# 🧪 Disaster Simulation

## Simulation Steps

1. Stopped Primary EC2
2. Disabled Primary RDS
3. Promoted RDS Read Replica
4. Verified DNS failover
5. Confirmed application availability from DR region

---

# 🔐 Security & Compliance

* IAM Least Privilege Access
* RDS Backup Retention Enabled
* S3 Versioning Enabled
* Health Checks & Monitoring Enabled
* Cross-region redundancy

Suitable for healthcare compliance requirements.

---

# 📊 Disaster Recovery Strategy Comparison

| Strategy          | Cost      | RTO       | RPO       |
| ----------------- | --------- | --------- | --------- |
| Backup & Restore  | Low       | High      | High      |
| Pilot Light       | Medium    | Medium    | Low       |
| Warm Standby      | High      | Low       | Very Low  |
| Multi-Site Active | Very High | Near Zero | Near Zero |

Selected Strategy: **Warm Standby**

Reason:
Balanced cost and high availability.

---

# 🚀 Deployment Method

Infrastructure deployed using:

* Terraform (Infrastructure as Code)

Commands used:

```bash
terraform init
terraform plan
terraform apply
```

---
