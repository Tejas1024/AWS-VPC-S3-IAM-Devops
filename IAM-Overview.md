# IAM-Overview.md

# IAM (Identity and Access Management) – AWS

## What is IAM?
- AWS service for defining who can access what and how in AWS
- Controls permissions (Least Privilege!)

## Components

- **Users:** Individual AWS identities (people, apps)
- **Groups:** Collections of users (e.g., Developers)
- **Roles:** Temporary permissions for AWS services (EC2, Lambda, etc)
- **Policies:** JSON documents listing allowed (or denied) actions

---

# Example IAM Policy

{
"Version": "2012-10-17",
"Statement": [
{
"Effect": "Allow",
"Action": "s3:",
"Resource": ""
}
]
}

 

*Above allows full S3 access for all resources*

---

# Best Practices

- Grant least required privilege
- Use MFA on important users/roles
- Rotate access keys regularly
- Use roles (not access keys) for EC2/Lambda, etc.
- Never share root credentials

---

# S3 & IAM Example Tasks

- Create 2 IAM users, 2 groups
- Add users to groups
- Assign AmazonS3FullAccess to one group
- Log in as that user and test S3 access

---

# Connecting S3 + IAM

- IAM user or role needs a policy permitting S3 actions
- Policy can target all S3 (as above) or just specific buckets/objects

---

# Quick Table

| Concept  | Description                                              |
|----------|----------------------------------------------------------|
| S3       | Object (file) storage and static web hosting             |
| Bucket   | S3 container for objects                                 |
| IAM      | Managing AWS users, permissions, roles                   |
| Policy   | Document granting/refusing rights for S3/buckets         |
| ACL      | Resource-level permission (fine-grained, sometimes used) |