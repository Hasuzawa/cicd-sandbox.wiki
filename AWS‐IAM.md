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

  user || -- |{ group : belongs-to
  group |o -- o{ role : has
  role |o -- o{ policy : is-granted

```

```mermaid
---
title: Relating IAM entity in Terraform
---
erDiagram
  user
  group
  role
  policy

  role_policy
  role_policy_attachment
  user_group_membership
  group_membership

  user || -- || user_group_membership : relate
  group }| -- || user_group_membership : relate

  user }| -- || group_membership : relate
  group || -- || group_membership : relate

  group || -- || group_policy_attachment : relate
  policy || -- || group_policy_attachment : relate
  
  role || -- || role_policy_attachment : relate
  policy || -- || role_policy_attachment : relate
  

  role || -- || role_policy : relate
  policy || -- || role_policy : relate
```