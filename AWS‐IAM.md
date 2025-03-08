## IAM

The prefix aws_iam is omitted here
```mermaid
---
title: IAM resource in Terraform
---
erDiagram
  user
  group
  role
  policy
  policy_attachment
  user_group_membership
  group_membership

  user || -- |{ group : belongs-to
  group |o -- o{ role : has
  role |o -- o{ policy : is-granted
  
```