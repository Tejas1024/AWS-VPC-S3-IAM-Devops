# S3-Overview.md

# S3 (Simple Storage Service) – Basics

## What is S3?
- Object-based storage for any data (files, images, video, backups, etc.)
- Store/retrieve unlimited data from anywhere, globally available

## Key Features

- **Object storage:** Stores data as objects, not files/blocks.
  - Each object has:
    - Data
    - Metadata
    - Key (unique name)
- Buckets: containers for objects, per-region, must be globally unique
- Supports objects up to 5 TB each
- **Versioning:** track changes over time
- **Replication:** copy data across regions automatically
- **Lifecycle Policies:** auto-move/delete older data
- **Encryption:** server-side & client-side
- **ACLs:** control permissions at object/bucket level
- **Static website hosting:** serve public HTML, images, etc.
- **Cross-region replication:** disaster recovery, lower latency for global users

---

# Storage Classes

| Class                | Use Case                      |
|----------------------|-------------------------------|
| S3 Standard          | Frequent access               |
| S3 Intelligent-Tiering| Automatic tier mgmt          |
| S3 Standard-IA       | Infrequent access             |
| S3 One Zone-IA       | Infreq., only 1 AZ            |
| S3 Glacier           | Archive, slower retrieval     |
| S3 Glacier Deep Arch | Long term, rare retrieval     |
| S3 RRS (deprecated)  | Non-critical, less durability |

---

# Bucket Naming Rules

- Lowercase letters, numbers, '.', '-'
- Must be globally unique
- Example: `myproject-bucket123`

# S3-CLI-Commands.md

# S3 CLI – Common AWS CLI Commands and Practice Tasks

## CLI Commands

aws s3 ls # List all buckets
aws s3 mb s3://bucketname # Make new bucket
aws s3 rb s3://bucketname # Remove bucket
aws s3 cp myfile.txt s3://bucket # Upload file to bucket
aws s3 sync . s3://bucket # Upload all files in folder
aws s3 rm s3://bucket/file.txt # Remove file from bucket

 

## Tasks

**Task 1:**  
- Create 2 buckets  
- Upload files  
- Copy an object from bucket1 to bucket2  
- Delete the copied file  

**Task 2:**  
- Upload 2 objects  
- Enable versioning on bucket  
- Delete a specific version  
- Download another version  
