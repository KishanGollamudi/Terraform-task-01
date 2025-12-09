# AWS VPC with Variable-Size Subnets
## Project: asymmetric-vpc-build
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

<img width="1920" height="1080" alt="1" src="https://github.com/user-attachments/assets/b770dec8-e4db-4df7-9e99-af2ae88531a2" />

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

<img width="1920" height="1080" alt="2" src="https://github.com/user-attachments/assets/001a1720-30c2-4018-9777-65e50249c530" />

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
<img width="1920" height="1080" alt="12" src="https://github.com/user-attachments/assets/3c1654d3-5b11-45e2-87d3-cfe9094ab1b6" />

<img width="1920" height="1080" alt="13" src="https://github.com/user-attachments/assets/4bc622d2-9d65-4e41-b709-a84f5d5fc9be" />

<img width="1920" height="1080" alt="14" src="https://github.com/user-attachments/assets/4e98f373-d3b6-4b90-8790-92cf7e967e69" />

### Trade-offs

⚠ Single point of failure (only one AZ has the NAT GW)
⚠ Cross-AZ charges for private subnets in other AZs

---

# 🧭 **5. Route Table Structure**

## **Public Route Tables**

* One route table **public subnet**
* Routes:

  ```
  0.0.0.0/0 → Internet Gateway
  ```
* Each route table is associated **only with its respective public subnet**

<img width="1920" height="1080" alt="9" src="https://github.com/user-attachments/assets/587d6c68-8f99-440e-b587-6f82e00c8aa3" />

---

## **Private Route Tables**

* One route table **private subnet**
* Default route:

  ```
  0.0.0.0/0 → NAT Gateway
  ```
* No shared route tables → each subnet remains isolated
<img width="1920" height="1080" alt="10" src="https://github.com/user-attachments/assets/6016954d-1df9-4cbd-ac5a-ecebd59a5b1e" />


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

<img width="1920" height="1080" alt="3" src="https://github.com/user-attachments/assets/1efeb8a8-364a-4e22-b649-c66fb9705b40" />
<img width="1920" height="1080" alt="4" src="https://github.com/user-attachments/assets/36f96efb-ba9e-4949-9b1f-e4a69fb8a0e7" />
<img width="1920" height="1080" alt="5" src="https://github.com/user-attachments/assets/530b8af5-6458-4912-b926-6898b7864619" />
<img width="1920" height="1080" alt="6" src="https://github.com/user-attachments/assets/f81a4652-01d2-433d-afee-d65397dff928" />
<img width="1920" height="1080" alt="7" src="https://github.com/user-attachments/assets/df56d9a2-ed57-4945-a3ea-86c4d727c7ad" />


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

<img width="1523" height="437" alt="15" src="https://github.com/user-attachments/assets/1a2c63b7-c7f0-4c03-a761-6ab1a2938b4b" />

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
