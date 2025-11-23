# VPC-Overview.md

# What is a VPC?

- **VPC (Virtual Private Cloud)** is an isolated, customizable virtual network inside AWS.
- Lets you securely launch EC2, DBs, and other resources in your own defined "data center" within AWS.

## IP Addressing in VPC

- IPv4: 4,294,967,296 possible addresses (2³²)
- **CIDR** (Classless Inter-Domain Routing): determines your VPC address range.

  - Example: `10.0.0.0/24`  
    - 24 network bits; 8 host bits  
    - 2⁸ = 256 total IPs (~251 usable per subnet after AWS reserves 5)

## What is a Subnet?

- Subdivide a VPC into **subnets**, each can be in its own Availability Zone (AZ).
- Public subnet: has internet access (via IGW)
- Private subnet: no direct internet access (for backend/db)

| Subnet Name | CIDR Range      | Example IP  | AZ          |
|-------------|-----------------|-------------|-------------|
| subnet-1    | 10.0.0.0/24     | 10.0.0.1    | us-east-1a  |
| subnet-2    | 10.0.1.0/24     | 10.0.1.1    | us-east-1b  |
| subnet-3    | 10.0.2.0/24     | 10.0.2.1    | us-east-1c  |
| subnet-4    | 10.0.3.0/24     | 10.0.3.1    | us-east-1d  |

## CIDR Notation Refresher

| CIDR | Total IPs | Usable IPs | Notes       |
|------|-----------|------------|-------------|
| /16  | 65536     | ~65531     | very large  |
| /24  | 256       | ~251       | typical     |
| /28  | 16        | ~11        | very small  |

---

## Key Concepts Table

| Concept         | Description                                       |
|-----------------|---------------------------------------------------|
| VPC             | Isolated virtual network in AWS                   |
| CIDR            | Defines the IP address range                      |
| Subnet          | Divide VPC into smaller networks                  |
| Public Subnet   | Internet accessible (via IGW)                     |
| Private Subnet  | No direct internet (backend, DB)                  |
| IGW             | Internet Gateway for VPC internet access          |
| NAT Gateway     | Private subnet outbound internet                  |
| Route Table     | Defines traffic routing                           |
| Security Group  | Controls inbound/outbound instance traffic        |
| EC2 in VPC      | Virtual server inside your custom network         |
