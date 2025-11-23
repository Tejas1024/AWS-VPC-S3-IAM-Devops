# VPC-Manual-Steps.md

# VPC Only – Step-by-Step Manual Creation

## 1. Create a VPC
- VPC Dashboard > Create VPC > VPC only
- Name, CIDR (example: 10.0.0.0/16)
- Creates base (empty) VPC

## 2. Create Subnets
- Public subnet (e.g., 10.0.1.0/24, us-east-1a)
- Private subnet (e.g., 10.0.2.0/24, us-east-1b)
- Repeat as needed per AZ/application type

## 3. Create Route Tables
- Public route table (for public subnet)
- Private route table (for private subnet)

## 4. Associate Subnets to Route Tables
- Public subnet → Public RT
- Private subnet → Private RT

## 5. Create and Attach IGW (Internet Gateway)
- Create > Name it
- Attach to VPC

## 6. Update Route Tables for Internet Access
- Public RT: Route 0.0.0.0/0 via IGW

## 7. Create NAT Gateway (in public subnet)
- Select public subnet, allocate Elastic IP for NAT
- Create

## 8. Route Private RT via NAT
- Private RT: Route 0.0.0.0/0 via NAT GW

## 9. Launch EC2s as needed
- Public: assign public IP, put in public subnet
- Private: no public IP, put in private subnet

## 10. SSH/Bastion Access
- Bastion host: connect via public EC2, then SSH onward to private

---

# Summary Table

| Component       | Purpose                                    |
|-----------------|--------------------------------------------|
| VPC             | Base network container                     |
| Subnet          | Split network into public/private zones     |
| Route Table     | Controls routing within VPC/subnet          |
| IGW             | Provides Internet to public subnet         |
| NAT Gateway     | Outbound Internet for private subnet       |
| EC2             | Server in subnet                           |
| Security Group  | Instance-level firewall                    |
| Bastion Host    | Bridge to access private subnet EC2s       |
