# **AWS VPC with Variable-Size Subnets**

### **Project: asymmetric-vpc-build**

---

## 📘 **Overview**

This project builds a **production-style AWS VPC architecture** using Terraform, featuring **variable-sized subnets** that simulate real enterprise network requirements.
The design includes:

* A `/16` VPC
* Six subnets of different sizes
* Internet Gateway
* **Single NAT Gateway**
* Dedicated route tables per subnet
* Strict public/private isolation
* Comprehensive tagging

---

# 🏗️ **1. VPC Configuration**

### **VPC Name:** `asymmetric-vpc`

### **Specifications**

* **CIDR Block:** `10.0.0.0/16`
* **DNS Hostnames:** Enabled
* **DNS Resolution:** Enabled

### **Tags (applied to all resources)**

```
Environment = "production"
Owner       = "network-team"
Project     = "asymmetric-vpc-build"
CostCenter  = "AWS-Networking"
```

---

# 🧩 **2. Subnet Architecture**

This VPC contains **six subnets**, each with a unique CIDR size to match expected IP usage.

| Subnet Name      | Required IPs | CIDR | Type    | Purpose                           |
| ---------------- | ------------ | ---- | ------- | --------------------------------- |
| Public Subnet A  | ~256         | /24  | Public  | Bastion host, ALB, small services |
| Public Subnet B  | ~4,096       | /20  | Public  | Medium-scale public workloads     |
| Public Subnet C  | ~8,192       | /19  | Public  | Large-scale ingress workloads     |
| Private Subnet A | ~1,024       | /22  | Private | App servers                       |
| Private Subnet B | ~512         | /23  | Private | Internal microservices            |
| Private Subnet C | ~8,192       | /19  | Private | Databases, internal clusters      |

### Additional Requirements

#### **Public Subnets**

* Deployed across **different AZs**
* Auto-assign public IPs enabled
* Routed to Internet Gateway

#### **Private Subnets**

* Placed in **different AZs**
* No auto-assign public IP
* Outbound internet via **single NAT Gateway**

### **Tagging for Subnets**

```
Tier = "public"  /  "private"
```

---

# 🌐 **3. Internet Gateway**

* Name: **asym-igw**
* Attached to the VPC
* Public route tables send default route to IGW

---

# 🔄 **4. NAT Gateway Design**

### **Strategy Used: Single NAT Gateway**

A **single NAT Gateway** is deployed in the **largest public subnet (Public Subnet C – /19)**.

### Why?

* Cost-efficient
* Simplifies routing
* Suitable for training environments and proof-of-concepts

### NAT Gateway Details

* Allocated a **dedicated Elastic IP**
* Private route tables send:

  ```
  0.0.0.0/0 → NAT Gateway
  ```

### Trade-offs

⚠ Single point of failure (only one AZ has the NAT GW)
⚠ Cross-AZ charges for private subnets in other AZs

---

# 🧭 **5. Route Table Structure**

## **Public Route Tables**

* One route table **per public subnet**
* Routes:

  ```
  0.0.0.0/0 → Internet Gateway
  ```
* Each route table is associated **only with its respective public subnet**

---

## **Private Route Tables**

* One route table **per private subnet**
* Default route:

  ```
  0.0.0.0/0 → NAT Gateway
  ```
* No shared route tables → each subnet remains isolated

---

# 🔗 **6. Subnet–Route Table Associations**

| Subnet    | Route Table Type | Default Route Target |
| --------- | ---------------- | -------------------- |
| Public A  | Public RT        | IGW                  |
| Public B  | Public RT        | IGW                  |
| Public C  | Public RT        | IGW                  |
| Private A | Private RT       | NAT GW               |
| Private B | Private RT       | NAT GW               |
| Private C | Private RT       | NAT GW               |

---

# 🏷️ **7. Resource Tagging Standard**

All resources include:

```
Environment = "production"
Owner       = "network-team"
Project     = "asymmetric-vpc-build"
CostCenter  = "AWS-Networking"
Tier        = "public" / "private"
```

This ensures:

* Cost tracking
* Ownership clarity
* Automation compatibility

---

# 🗺️ **8. High-Level Architecture Diagram**

```
                              +------------------------+
                              |       Internet         |
                              +-----------+------------+
                                          |
                                      (IGW)
                                          |
    --------------------------------------------------------------------
    |                        VPC: 10.0.0.0/16                         |
    |                                                                  |
    |  Public A (/24)    Public B (/20)    Public C (/19)             |
    |      AZ-a              AZ-b              AZ-c                    |
    |                                          |                       |
    |                                   +--------------+               |
    |                                   | NAT Gateway  |               |
    |                                   | (EIP attached)|              |
    |                                   +-------+------+               |
    |                                           |                      |
    |------------------------------------------------------------------|
    | Private A (/22)  Private B (/23)   Private C (/19)              |
    |     AZ-a             AZ-b              AZ-c                     |
    |      |                 |                 |                      |
    |  Routes → NAT GW   Routes → NAT GW   Routes → NAT GW            |
    -------------------------------------------------------------------
```

---

# 🚀 **9. Deployment Instructions**

### 1️⃣ Initialize Terraform

```sh
terraform init
```

### 2️⃣ Validate configuration

```sh
terraform validate
```

### 3️⃣ Preview changes

```sh
terraform plan
```

### 4️⃣ Apply infrastructure

```sh
terraform apply -auto-approve
```

### 5️⃣ Destroy (optional)

```sh
terraform destroy
```

---

# 📝 **10. Project Justification**

This architecture showcases:

* Asymmetric subnet sizing (realistic enterprise requirement)
* Strict isolation between public and private network tiers
* Per-subnet routing for control and visibility
* Single NAT Gateway for cost efficiency (training environments)
* Strong tagging for governance and cost allocation

---

# ✅ **Conclusion**

This Terraform-driven project demonstrates a **production-grade AWS networking setup**, including:

✔ Custom subnet IP planning
✔ Clear separation between public & private resources
✔ Internet access through IGW & NAT
✔ Dedicated route tables per subnet
✔ Strong tagging practices

---
