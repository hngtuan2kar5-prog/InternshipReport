---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### WEEK 6 OBJECTIVES:

- Participate in CPAWS architecture research and clarify AWS component boundaries.
- Review IAM permissions for Lambda, S3, DynamoDB, and API-serving components.
- Study storage, databases, caching, and architecture cost estimation.

### WEEK 6 TASKS:

| **Day** | **Tasks** | **Start date** | **End date** | **References** |
|:---:|---|:---:|:---:|---|
| **2** | Attend the architecture research session. Review the system's major components and discuss identity, data-flow, and security boundaries.<br><br>**Supplementary learning:** Study Amazon ElastiCache/Redis: caching use cases, clusters, and application connectivity. | 19/10/2026 | 19/10/2026 | [Team meeting notes (19/10/2026); AWS Architecture Center](https://aws.amazon.com/architecture/) |
| **3** | Study IAM execution roles and resource-based permissions for scheduled ingestion, prediction processing, and application access.<br><br>**Supplementary learning:** Review advanced networking: VPC endpoints, PrivateLink, Peering, and Transit Gateway. | 20/10/2026 | 20/10/2026 | [AWS Lambda permissions; IAM documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| **4** | Review S3 and DynamoDB access patterns, including least-privilege permissions for reading source data and writing forecast records.<br><br>**Supplementary learning:** Study CloudFormation and Infrastructure as Code; read the structure of a template. | 21/10/2026 | 21/10/2026 | [Amazon S3 User Guide; DynamoDB Developer Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| **5** | Attend the team session to finalize the architecture direction and discuss initial budget assumptions. Review the role of storage and database services.<br><br>**Supplementary learning:** Review the high-availability WordPress architecture with ALB, Auto Scaling, RDS, and CloudFront conceptually. | 22/10/2026 | 22/10/2026 | [Team meeting notes (22/10/2026); AWS Pricing Calculator](https://calculator.aws/) |
| **6** | Consolidate architecture notes and list security, storage, resilience, and cost questions that need follow-up. Study RDS and ElastiCache use cases as supplementary learning.<br><br>**Supplementary learning:** Summarize IaC, HA, and networking principles relevant to understanding CPAWS architecture. | 23/10/2026 | 23/10/2026 | [AWS Well-Architected; Amazon RDS documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html | https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |

### WEEK 6 ACHIEVEMENTS:

1. Participated in the 19 and 22 October architecture sessions and contributed to reviewing service boundaries and operating assumptions.
2. Organized IAM, S3, DynamoDB, cost, and security considerations for follow-up.

