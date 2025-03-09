## IAM

The prefix aws_iam_ is omitted here
```mermaid
---
title: IAM resource in Terraform
---
erDiagram
  user
  group
  role
  policy

  user |o -- o{ group : can-belong-to
  group |o -- o{ role : can-act-as
  role |o -- o{ policy : can-be-granted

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
AWS role can be assigned to resource and external agents as well, thus it is the most flexible unit to control acl.

user and group are more for human users


### Assign policy to ec2 instances

```mermaid
---
title: From policy to ec2
---
erDiagram
  policy
  role
  instance_profile
  instance
  
  policy }| -- |{ role : relate
  role || -- || instance_profile : relate
  instance_profile || -- || instance : assigned-to
```


## Best Practice

- The path argument of user, group, role can be used as a filtering condition when applying policy
[aws blog on iam paths](https://aws.amazon.com/blogs/security/optimize-aws-administration-with-iam-paths/)