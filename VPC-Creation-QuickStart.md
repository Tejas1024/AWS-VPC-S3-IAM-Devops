# VPC-Creation-QuickStart.md

# VPC Creation (Quick Start – "VPC and more")

1. Open AWS Console > VPC service
2. Click “Create VPC”
3. Choose **“VPC and more”** (recommended – creates subnets, gateways, routing automatically)
4. Fill:
    - Name: _your-VPC-name_
    - IPv4 CIDR block: _e.g., 10.0.0.0/16_
    - Number of AZs: (e.g., 2 or 3)
    - Number of public subnets (for public-facing resources)
    - Number of private subnets (for internal resources)
    - Enable NAT Gateway if you want private to have outbound internet
5. Click **Create VPC**

**What happens:**  
AWS auto-creates VPC, public/private subnets, route tables, IGW, NAT, and associates all.

---

# EC2 Launch in New VPC

1. Go to EC2
2. Create New Instance
3. Select AMI (Ubuntu, Amazon Linux, etc.)
4. Choose Instance Type
5. Network settings:
    - Select your VPC
    - Choose subnet (select *public* for public IP)
    - Enable auto-assign public IP if needed
    - Attach or create Security Group
6. Launch!

---

# Security Group Example

- Edit inbound rules as needed:
  - HTTP (80): Enable for web
  - HTTPS (443): Enable for secure web
  - SSH (22): Enable for remote terminal _(limit to your IP!)_
- Save after updating rules

---

# Cleaning Up

Before deleting a VPC:
- Terminate EC2s
- Delete subnets, NAT, route tables, IGW
- Only then delete VPC
